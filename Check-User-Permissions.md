# Check Permissions Script

If you are wanting to check a user's permissions _**before**_ they try to connect to your OpenVPN server, you can use the `checkUser.php` script to verify.

The `checkUser.php` script will output the following information:

* The IP ranges / addresses (and specific port / protocol if defined) they're allowed to access
* The associated IPv4 / IPv6 network DN that the rules originates from
* The simulated IPTables commands that the script will run on user connect

## Example usage

Make sure your `config.php` is configured correctly to connect to your LDAP server. Afterwards, simply pass the user's common name to the script to see the output:

    [root@vpn-server]: /etc/openvpn/openvpn-php-access # php checkUser.php example.user
    10.30.0.10/32 on tcp/53 (cn=EC2_DNS-Server,ou=IPv4,ou=Networks,o=Company,dc=company,dc=com)
    10.30.0.10/32 on udp/53 (cn=EC2_DNS-Server,ou=IPv4,ou=Networks,o=Company,dc=company,dc=com)
    10.90.0.0/23 (cn=VPC_Admin-Subnet,ou=IPv4,ou=Networks,o=Company,dc=company,dc=com)
    10.91.56.3/32 on tcp/3306 (cn=RDS_Database2,ou=IPv4,ou=Networks,o=Company,dc=company,dc=com)
    iptables rules:
    sudo iptables --table nat --new-chain <userIP>
    sudo iptables --table nat --append  POSTROUTING --source <userIP>/32 --jump <userIP> -m comment --comment example.user
    sudo iptables --table nat --insert <userIP> 1 --out-interface eth0 --source <userIP>/32 --destination 10.30.0.10/32 --protocol tcp --destination-port 53 --jump MASQUERADE
    sudo iptables --table nat --insert <userIP> 1 --out-interface eth0 --source <userIP>/32 --destination 10.30.0.10/32 --protocol udp --destination-port 53 --jump MASQUERADE
    sudo iptables --table nat --insert <userIP> 1 --out-interface eth0 --source <userIP>/32 --destination 10.90.0.0/23 --jump MASQUERADE
    sudo iptables --table nat --insert <userIP> 1 --out-interface eth0 --source <userIP>/32 --destination 10.91.56.3/32 --protocol tcp --destination-port 3306 --jump MASQUERADE
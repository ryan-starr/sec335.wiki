updated portscanner script from 2.1 to search /24 for DNS port (53)
[portscanner2.sh](https://www.github.com/ryan-starr/sec335/blob/main/week3/portscanner2.sh)

dns reverse lookup script, resolves hostnames from IP addresses when given range and specified DNS server IP
[dns-resolver.sh](https://www.github.com/ryan-starr/sec335/blob/main/week3/dns-resolver.sh)

finding DNS server through Nmap one-liner:<br></br>
sudo nmap -Pn -p 53 --open -oG dns-servers2.txt 10.0.5.0/24

filtered results in dns-servers2.txt:<br></br>
cat dns-servers2.txt | grep -v Nmap | grep -v / | cut -d ' ' -f 2

nmap -sL command to list all resolved hostnames with a specified dns:<br></br>
sudo nmap -sL 10.0.5.2-254 --dns-servers 10.0.5.22 | grep 'Nmap scan report for' | grep '(' | cut -d ' ' -f 5-

zone transfer document filtering one-liner:<br></br>
cat zt.txt | grep -E '([0-9]{1,3}\.{3}[0-9]{1,3}' | awk {'print $1","$5'} | grep -v ";"
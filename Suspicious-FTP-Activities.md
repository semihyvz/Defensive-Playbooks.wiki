To display information about active FTP connections, you can use the netstat command with the `-a` option, which will show all connections, and the `-n` option, which will display the connections without attempting to resolve the hostnames. You can also use the `-p` option followed by FTP to display only `FTP `connections.

Example of the command that will list all active FTP connections, including the local and remote IP addresses, the local and remote ports, and the state of the connection:

``netstat -anp FTP``

This will display a list of all active FTP connections on the machine. You can then inspect the connections to look for any suspicious activity, such as connections to unknown IP addresses or connections from unexpected locations.




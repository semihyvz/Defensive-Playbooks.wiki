# Hunting Suspicious TCP Connections on Windows

1. Open the Command Prompt by pressing the `Windows key + R`, typing "**cmd**" into the Run dialog, and pressing Enter.

2.  At the command prompt, type `netstat -anb` and press **Enter**. This will list all active TCP connections, along with the PID of each connection and the name of the program that is using the connection.

3. Look through the list of connections and identify any that seem suspicious. These may be connections to unfamiliar IP addresses or ports, or connections from programs that you do not recognize.

4. To view the details of a specific process, type `tasklist /FI "PID eq [PID]"`, replacing [**PID**] with the PID of the process that you want to view. This will display detailed information about the process, including its name, memory usage, and status.

5.  If you find a suspicious process, you can terminate it by using the `taskkill` command. For example, to terminate a process with `PID 1234`, you would type `taskkill /PID 1234 /F` and press **Enter**.

## Listing Connections

To list all TCP and UDP connections on a Windows machine, you can use the netstat command in the Command Prompt. The -a option will show all connections, while the -n option will display the connections without attempting to resolve the hostnames. To display only TCP and UDP connections, you can use the -p option followed by TCP or UDP.

* **`netstat -anp TCP`**
* **`netstat -anp UDP`**

### How to list active TCP and UDP connections, including the local and remote IP addresses, the local and remote ports, and the state of the connection?

### TCP Connections

* All TCP connections;

**`Get-NetTCPConnection`**

* Established TCP connections;

**`Get-NetTCPConnection -State Established`**
This command gets all TCP connections that have an Established state.


* Internet TCP connections;

**`Get-NetTCPConnection -AppliedSetting Internet`**
This command gets all TCP connections that use a TCP applied setting of Internet.



* UDP connections;

**`Get-NetUDPConnection`**

You can also use the `-Property` parameter to specify which properties of the connection you want to display. For example, the following command will display only the local and remote IP addresses and the local and remote ports of the active TCP connections:

**`Get-NetTCPConnection -Property LocalAddress, RemoteAddress, LocalPort, RemotePort`**


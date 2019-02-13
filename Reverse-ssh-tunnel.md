## Reverse ssh tunnel
My use case is to ssh on a linuxbox which is behind a firewall, from my remote server.

To setup ssh access I will have to create a reverse ssh tunnel between the linuxbox and a remote server that has public IP configured to access it from internet.

Once the tunnel has been established between the linuxbox and remote server, I should be able to access the linuxbox from my personal laptop via the remote server.

Refer below diagram for setup understanding.

![reverse ssh setup diagram](https://github.com/saurinchauhan/shell-scripting/blob/master/reverse_ssh/reverse_ssh_tunnel.png)

For the setup I need 3 systems.
1. Linuxbox that is behind a firewall(Let's assume it's IP is 192.168.0.10)
2. Remote server with public access (Let's assume it is accessible with reverse-ssh.com domain)
3. A Laptop/PC with internet access

You must have ssh service installed on all 3 systems.
Now to enable reverse ssh on Linuxbox run below command,

`ssh -N -R 7001:localhost:22 username@reverse-ssh.com`

Explaination:
-N 
 



 
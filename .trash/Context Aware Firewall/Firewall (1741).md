To determine wether the network connection uses TCP or UDP:-

- **Inspect IP header of each packet**  (it stores the information about the protocol used for transporting data over the network)
- Command line tool :- tcpdump (show all header file of each packet) 
- ``to only show info about tcp or udp use this flag
  ``  tcpdump -n src 192.0.2.0/29 and 'tcp'
  ``  tcpdump -n src 192.0.2.0/29 and 'udp'

- If the Internet header says 6 it's using tcp protocol
- if the internet header says 17 it's using udp protocol
- 
### lecture
- Exchanging data
- I want (IP address #1) to talk to (IP address #2).
- Internet: combo pf IP and TCP
- HTTP is a layer on top of TCP


![OSI model](https://www.google.com/url?sa=i&source=images&cd=&ved=2ahUKEwic9ebCp9blAhVYgp4KHQDDBC4QjRx6BAgBEAQ&url=https%3A%2F%2Fmedium.com%2F%40int0x33%2Fday-51-understanding-the-osi-model-f22d5f3df756&psig=AOvVaw0BwFcE3BiOl_8F91t-NS83&ust=1573154549250295)

#### TCP connection
- HOST says that client(s) can connect to an address and port
- It uses events to facilitate the connection process. 
- Sends data <--> using _streams_.
- Streams are small, string based data packets.
- ORDER MATTERS


#### Node and the net library

***

### TCP (Transmission Control Protocol) Explained
[link](https://www.lifewire.com/tcp-transmission-control-protocol-3426736)
- Ensures reliable data transmission.
  - Reliable means:
    - No data lost, all reach destination
    - No delay
    - Reassembled in correct order.
- Done in layers and the set of layers is called a _protocol stack_.
- Uses Port 80

***

### TCP (Transmission Control Protocol)
[link](https://searchnetworking.techtarget.com/definition/TCP)
- "TCP works with the Internet Protocol (IP), which defines how computers send packets of data to each other."
- "The TCP stack divides the file into packets, numbers them and then forwards them individually to the IP layer for delivery."

#### TCP/IP Stack
![stack](https://www.researchgate.net/publication/327483011/figure/fig2/AS:668030367436802@1536282259885/The-logical-mapping-between-OSI-basic-reference-model-and-the-TCP-IP-stack.jpg)
[image link](https://www.researchgate.net/figure/The-logical-mapping-between-OSI-basic-reference-model-and-the-TCP-IP-stack_fig2_327483011)


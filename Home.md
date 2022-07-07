This is a project that I did for my network course at university. As the name indicates, It basically traces TCP packets that your system sends or receives in the network, And then comes to the conclusion whether a port is open on a specific IP address or not.

![Untitled](https://user-images.githubusercontent.com/16610451/177867333-11eb3e95-4ef3-431b-aaea-ed67263bb80c.jpg)

In the case you want to scan a range of ports on a specific IP address, you need to make something like N-Map (click here) to send TCP requests to the given port range, and then the mini-wireshark tells you if the port is open on that IP address or not. note that this project only works for TCP connections, And it won't be useful if you want to trace any other protocol but TCP(Like UDP connections).
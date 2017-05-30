When using a FireWire transport, you will probably need to increase the hypervisor packet polling rate. And here's why.

Microsoft kernel debug driver for 1394 transport does not support reliable writes. It is implemented in a race condition manner, that is, it attempts to perform a write transaction, wait for the ack from the other endpoint for a little amount of time, and then cancels the transaction.
![Time window mismatch](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/fwpoll1.png)

So, in order the hypervisor to see the incoming data, it must poll it within the time window of a write transaction. I'm not going into the specific details about the time slices, but it is clear that the more frequent the polls are, the more chance for us to see the data.
![Time window race won](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/fwpoll2.png)
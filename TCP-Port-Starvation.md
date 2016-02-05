Today I did a remote access to HKSILE CAD system. The CAD Server 2 got NIC hang at around 8:20pm 08-11-2015.
From the Event Viewer I found there is “**Event 4227**” around same time. The message of this event is:
 
> _TCP/IP failed to establish an outgoing connection because the selected local endpoint was recently used to connect to the same remote endpoint. This error typically occurs when outgoing connections are opened and closed at a high rate, causing all available local ports to be used and forcing TCP/IP to reuse a local port for an outgoing connection. To minimize the risk of data corruption, the TCP/IP standard requires a minimum time period to elapse between successive connections from a given local endpoint to a given remote endpoint._
 
By googling I found it’s called “**TCP port starvation**” issue: http://www.ittrainingday.com/2012/12/windows-server-tcp-port-starvation.html
 
And it suggests to change registry **TcpTimedWaitDelay** to a smaller number.
I will change it in HKSILE and see whether it can solve the problem or not.

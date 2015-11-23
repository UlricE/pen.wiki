Pen 0.32 will have built-in tarpit support in its <a href="http://morestuff.siag.nu/2015/04/16/direct-server-return/">Direct Server Return</a> mode. The feature is enabled by specifying an access control list against which incoming requests are matched. Matching destination addresses will make Pen do two things:

1. Reply to ARP requests to such addresses.
2. Reply to TCP SYN with SYN+ACK.

The idea behind tarpitting is to slow down network scanning by giving lots of false positives. Pen does this with very little load and without having to manage any state.

Here is an example command line.

    pen -df -O "acl 1 permit 192.168.2.11" -O "tarpit_acl 1" -O "dsr_if eth1" 192.168.2.10:80 192.168.2.2 192.168.2.3

Let's go through that option by option.

<code>acl 1 permit 192.168.2.11</code> creates an entry in access list 1 which matches IP address 192.168.2.11. All other IP addresses will be rejected, i.e. ignored.

<code>tarpit_acl 1</code> makes Pen use access list 1, the one with 192.168.2.11 as its sole entry, to match destination addresses.

<code>dsr_if eth1</code> makes Pen use eth1 as the network interface where all direct server return processing is performed.

<code>192.168.2.10:80</code> is the address and port where Pen listens for legitimate requests. They will be forwarded to the backend servers.

<code>192.168.2.2</code> and <code>192.168.2.3</code> are the backend servers. They have web servers listening on port 80 and IP address 192.168.2.10 configured on a loopback interface. See <a href="https://github.com/UlricE/pen/wiki/Direct-Server-Return">the Wiki</a>.

Let's try making a legitimate request.

    ulric@debtest:~/Git/pen$ curl http://192.168.2.10/cgi-bin/remote_addr
    192.168.1.1

That worked fine. Frames from us go to Pen, Pen forwards them to one of the web servers, the web server replies directly to us. In Wireshark we see:

<a href="http://media.siag.nu/2015/11/dsr.png"><img src="http://media.siag.nu/2015/11/dsr.png" alt="dsr" width="600" height="364" class="alignnone size-medium wp-image-266" /></a>


But what happens when we try the same thing on a tarpitted address?

    ulric@debtest:~/Git/pen$ curl http://192.168.2.11/cgi-bin/remote_addr
    ^C

It just hangs. We send SYN, Pen replies with SYN+ACK, we send ACK and think that the TCP handshake is done. So we send the HTTP request, which Pen ignores. We send it again. Pen ignores it again, and so on. Here's what that looks like in Wireshark:

<a href="http://media.siag.nu/2015/11/tar.png"><img src="http://media.siag.nu/2015/11/tar.png" alt="tar" width="600" height="364" class="alignnone size-medium wp-image-267" /></a>


Access control lists are a very flexible way to control the tarpit functionality in Pen and have it tarpit every address in a subnet (except those it shouldn't). As an example, think of a network with the following hosts:

    192.168.2.1     gateway
    192.168.2.2     web server 1
    192.168.2.3     web server 2
    192.168.2.10    load balanced address

The corresponding ACL would be created like this:

    acl 1 deny 192.168.2.1
    acl 1 deny 192.168.2.2
    acl 1 deny 192.168.2.3
    acl 1 deny 192.168.2.10

Anything Pen sees that is not destined for one of these addresses will be tarpitted.


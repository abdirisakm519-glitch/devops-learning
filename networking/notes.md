Networking Notes — My Understanding After the EC2 Assignment

What I Learned

Completing the EC2 course assignment taught me the following:

The domain name I initially created through Cloudflare was checked against the TLD to see if it was available before Cloudflare provided it to me. It then provided me with an IPv4 address that was registered to me. DNS is the process of converting domain names into IP addresses.

I then set up an AWS instance and pointed my Cloudflare domain to it using a DNS A record. I used my private IP to connect to the network, and my router enabled my IP address to be translated from a private IP to a public one when I connected to the NGINX website. The public IP was later fed through the router back to my device, along with the NGINX website content, so I could access it.

When I set up my AWS account, I also kept my IP address private and enforced security through firewalls, so that only my IP address could connect to it (via SSH).

The OSI model also applied here, as the sender. Physical data was transferred as raw bits through cables to my device, which was then converted into frames and connected to my device through switches and MAC addresses. This then went to the network layer, which is the part where AWS connects to the instance through routers and IP addresses. This then went to the TCP section, where a handshake occurred and the information was sent to port 80, which was listening. This enabled a session to exist and provided continuity. The data was then formatted and made readable, and finally passed to the application layer, which provided me with a connection to my website that I could physically see.

I also realised that BGP exists in the background, as routers were connected separately, since different servers were used, in comparison to OSPF.

Corrections I Learned Along the Way


AWS and Cloudflare aren't actually "connected" as accounts — I simply took the public IP AWS gave me and manually entered it into a DNS A record on Cloudflare. The two platforms don't communicate with each other directly.
The IP translation I described isn't a single process — there are two separate NAT translations happening: one on my home network (my router translating my private IP to my home's public IP) and one on AWS's network (translating the EC2 instance's private IP to its public IP). More specifically, my home router uses PAT (Port Address Translation), since multiple devices on my network share one public IP, distinguished by port numbers.
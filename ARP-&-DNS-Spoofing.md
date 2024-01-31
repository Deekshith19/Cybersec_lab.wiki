##  ETTERCAP
Ettercap is a comprehensive, open-source network security tool used for analyzing, monitoring, and manipulating network traffic in a computer network. Originally developed for Unix-like operating systems, it has since been adapted for Windows as well. Ettercap operates as a man-in-the-middle (MITM) attack tool, allowing cybersecurity professionals, penetration testers, and ethical hackers to inspect and modify data as it passes through a network

### Familiarization with tool
So here we set the interface on which have to start sniffing and related attacks. Then we start sniffing on the interface
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/a6dd7fd9-798a-4223-b1be-8dabcc592af2)


## ARP SPOOFING
> ARP spoofing is the process of linking an attacker’s MAC address with the IP address of a legitimate user on a local area network using fake ARP messages. As a result, data sent by the user to the host IP address is instead transmitted to the attacker

### CAUSE OF ATTACK
> The main cause of ARP spoofing attacks is the fundamental trust issue within the Address Resolution Protocol (ARP) itself. ARP is a network communication protocol that helps devices translate IP addresses, which are easy for humans to remember, into MAC addresses, which are the unique identifiers used by network devices.

### PREVENTION
> We can prevent it by implementing the IDS(Intrusion detection system).
Using the Arp-spoof detecting software.

### PERFORMING THE ATTACK
> First we discover all the hosts and choose the target on which we want to perform ARP spoofing attack.
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/92da6986-1344-4c7c-a404-72a6208c4e19)

To find the Victim gateway.
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/24a6bd04-0b54-4647-b4d2-9ffe7da60c50)

So here the target is 192.168.213.131 and the target gateway is 192.168.213.2
Then we perform the ARP poisoning attack
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/f03033a9-cd2d-4f23-a8f4-aa76881e0996)

Now we can see that we are able to see the traffic. So our attack is successful.
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/cba7f8c3-538a-4b6f-8fb7-19842c4d86fa)

When analyze the Splunk reports we can see that http request was successful but there was no sign of showing ARP spoof.



## DNS SPOOFING
> In a DNS spoofing attack, the attacker exploits vulnerabilities in the DNS resolution process to provide false information to a DNS resolver, which is responsible for translating domain names into IP addresses. The goal of DNS spoofing is to redirect users to a fraudulent website or to intercept sensitive information.

### CAUSE OF ATTACK
> 1. Weaknesses in DNS Protocol: The DNS protocol itself can have vulnerabilities that attackers exploit. For example, if the DNS messages are not adequately protected, an attacker might inject false DNS responses into the system.
> 2. Lack of DNS Security Extensions (DNSSEC): DNSSEC is a suite of extensions to DNS designed to add an additional layer of security by signing DNS data with cryptographic signatures. If DNSSEC is not implemented or configured incorrectly, it can leave the DNS system susceptible to spoofing attacks.

### PREVENTION
> To prevent DNS spoofing, organizations and individuals should implement several key measures. Firstly, deploy DNS Security Extensions (DNSSEC) to authenticate and verify the integrity of DNS data through cryptographic signatures. Additionally, configure DNS resolvers to limit open access, ensuring they respond only to authoritative queries.

### PERFORMING THE ATTACK
> So to perform the attack we will be using the dns spoof plugin that is available in Ettercap that we previously used. And we also have to modify /etc/ettercap/etter.conf file and /etc/ettercap/etter.dns to change to perform the dns spoofing attack.
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/5adac910-c142-411d-b110-63009aa8bb5a)


Turn on the redirection and which website we spoof the DNS. So first start the dns spoofing using the plugin in the Ettercap plugins.
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/75706ac5-9488-4843-bc40-062b8706b54b)


So we can see that we have dns_spoof plugin. After starting the dns spoofing we will use Arp poisoning again to make the attack successful. We will add all the gate way as the first target and others host as the second target. Now if we try to navigate to the specified website it should go to Apache server running on the attacker machine.
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/aa1f6988-8817-400c-8bb7-f78b2b08f6c9)
When searched for www.amrita.edu the victim is being redirected to a custom Apache server.


### Splunk Logs
> So we can see in the splunk logs that we were redirected to other website that is a Apache server.

![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/f2d1f91e-5233-4fd2-be8e-d60bb33e3d94)

# Incident Report Analysis

# Instructions
As you continue through this course, you may use this template to record your findings after completing an activity or to take notes on what you've learned about a specific tool or concept. You can also use this chart as a way to practice applying the NIST framework to different situations you encounter.

|   |   |
| --- | --- |
| Summary | The organization experienced a DoS attack which affected the internal network for 2 hours, meaning users were unable to access business critical resources due to an ICMP packet flood attack which stopped all servers. |
| Identify | The security team |
| Protect | The security team initially responded to the incident by blocking all incoming ICMP packets to protect the network from further attack and allow time for the network to return to normal operating parameters. They also stopped all non-critical network services by taking them offline and restored critical network services to allow business critical work to resume. |
| Detect | After the incident, the security team investigated the nature of the attack with the aim of identifying the vulnerability that allowed access to the network. Through analysis of logs, the team identified that the attack was an ICMP packet flood attack which took advantage of an unconfigured firewall to flood the network with ICMP requests, overwhelming the server, and stopping all access. At the time of the attack there was no IDPS in place and no network monitoring, therefore, this DoS attack lasted for about 2 hours before security team were able to effectively restore the network to normal functions. |
| Respond | The security team responded by implementing four additional security hardening measures as a defence in depth approach. These were: 
	•	A new firewall rule to limit the rate of incoming ICMP packets
	•	Source IP address verification on the firewall to check for spoofed IP addresses on incoming ICMP packets
	•	Network monitoring software to detect abnormal traffic patterns
	•	An IDS/IPS system to filter out some ICMP traffic based on suspicious characteristics |
| Recover | During this incident, the downtime on the network was significant at 2 hours and affected business and customer operations significantly as all network traffic was disrupted. After the network was restored to proper function, the security team looked to ensure quicker recovery to such events in future. To ensure better recover I recommend a network segmentation strategy in which business critical services and data are stored on a separate subnet with higher levels of security through more sophisticated encryption and next generation firewalls, with an IDPS behind it. This will ensure that if the public network experiences an attack, critical business operations can resume uninterrupted while the security team resolve issues on other subnets.|
|Reflections/Notes | Overall, before this incident, the security posture of the organisations network was weak and an unconfigured firewall permitted a DoS attack which significantly disrupted network operations. An in depth analysis of the event has allowed the security team to present recommendations of security hardening measures to decrease the network attack surface and strengthen the organisations security posture. |
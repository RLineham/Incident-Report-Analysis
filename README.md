# Incident Report Analysis

## Instructions
As you continue through this course, you may use this template to record your findings after completing an activity or to take notes on what you've learned about a specific tool or concept. You can also use this chart as a way to practice applying the NIST framework to different situations you encounter.

## Scenario
You are a cybersecurity analyst working for a multimedia company that offers web design services, graphic design, and social media marketing solutions to small businesses. Your organization recently experienced a DoS attack, which compromised the internal network for two hours until it was resolved.

During the attack, your organization’s network services suddenly stopped responding due to an incoming flood of ICMP packets. Normal internal network traffic could not access any network resources. The incident management team responded by blocking incoming ICMP packets, stopping all non-critical network services offline, and restoring critical network services. 

The company’s cybersecurity team then investigated the security event. They found that a malicious actor had sent a flood of ICMP pings into the company’s network through an unconfigured firewall. This vulnerability allowed the malicious attacker to overwhelm the company’s network through a denial of service (DoS) attack. 

To address this security event, the network security team implemented: 

A new firewall rule to limit the rate of incoming ICMP packets

Source IP address verification on the firewall to check for spoofed IP addresses on incoming ICMP packets

Network monitoring software to detect abnormal traffic patterns

An IDS/IPS system to filter out some ICMP traffic based on suspicious characteristics

As a cybersecurity analyst, you are tasked with using this security event to create a plan to improve your company’s network security, following the National Institute of Standards and Technology (NIST) Cybersecurity Framework (CSF). You will use the CSF to help you navigate through the different steps of analyzing this cybersecurity event and integrate your analysis into a general security strategy. We have broken the analysis into different parts in the template below. You can explore them here:

Identify security risks through regular audits of internal networks, systems, devices, and access privileges to identify potential gaps in security. 

Protect internal assets through the implementation of policies, procedures, training and tools that help mitigate cybersecurity threats. 

Detect potential security incidents and improve monitoring capabilities to increase the speed and efficiency of detections. 

Respond to contain, neutralize, and analyze security incidents; implement improvements to the security process. 

Recover affected systems to normal operation and restore systems data and/or assets that have been affected by an incident. 

|   |   |
| --- | --- |
| Summary | The organization experienced a DoS attack which affected the internal network for 2 hours, meaning users were unable to access business critical resources due to an ICMP packet flood attack which stopped all servers. |
| Identify | The security team |
| Protect | The security team initially responded to the incident by blocking all incoming ICMP packets to protect the network from further attack and allow time for the network to return to normal operating parameters. They also stopped all non-critical network services by taking them offline and restored critical network services to allow business critical work to resume. |
| Detect | After the incident, the security team investigated the nature of the attack with the aim of identifying the vulnerability that allowed access to the network. Through analysis of logs, the team identified that the attack was an ICMP packet flood attack which took advantage of an unconfigured firewall to flood the network with ICMP requests, overwhelming the server, and stopping all access. At the time of the attack there was no IDPS in place and no network monitoring, therefore, this DoS attack lasted for about 2 hours before security team were able to effectively restore the network to normal functions. |
| Respond | The security team responded by implementing four additional security hardening measures as a defence in depth approach. These were: 1. A new firewall rule to limit the rate of incoming ICMP packets. 2. Source IP address verification on the firewall to check for spoofed IP addresses on incoming ICMP packets. 3. Network monitoring software to detect abnormal traffic patterns. 4. An IDS/IPS system to filter out some ICMP traffic based on suspicious characteristics |
| Recover | During this incident, the downtime on the network was significant at 2 hours and affected business and customer operations significantly as all network traffic was disrupted. After the network was restored to proper function, the security team looked to ensure quicker recovery to such events in future. To ensure better recover I recommend a network segmentation strategy in which business critical services and data are stored on a separate subnet with higher levels of security through more sophisticated encryption and next generation firewalls, with an IDPS behind it. This will ensure that if the public network experiences an attack, critical business operations can resume uninterrupted while the security team resolve issues on other subnets.|
|Reflections/Notes | Overall, before this incident, the security posture of the organisations network was weak and an unconfigured firewall permitted a DoS attack which significantly disrupted network operations. An in depth analysis of the event has allowed the security team to present recommendations of security hardening measures to decrease the network attack surface and strengthen the organisations security posture. |
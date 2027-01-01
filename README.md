# Poison-ARP-and-Analyze-with-Wireshark
Hands on cybersecurity lab demonstrating ARP spoofing(Poisoning) attack in a controlled environment and analysing the resulting network traffic, duplicate MAC conflicts.
A hacker would use ARP-Poisoning to position themselves as a "Man-in-the-middle" on a network, intercepting traffic meant for other devices

# As I start to capture traffic from this interface "enp2s0
<img width="3071" height="1627" alt="image" src="https://github.com/user-attachments/assets/ac9fc5da-2a9f-4d19-9a40-962e46c0cc54" />

* Captured 500 packets for analyses, and I will "ARP" filter to display only the packets for "ARP"
<img width="3082" height="1604" alt="image" src="https://github.com/user-attachments/assets/f33bdba5-6a8d-4c3c-b737-d2391607eb54" />

* As I was inspecting each packets, this IP Address 192.168.0.2 caught my attention, first everything started as a broadcast message where this IP Address 192.168.0.47 is trying to know the MAC Address of 192.168.0.2 
<img width="3071" height="1627" alt="image" src="https://github.com/user-attachments/assets/75389628-9f45-4719-a124-07c6540cfce3" />

* 👆👆 We all know how in a Switch device how ARP works, where the broadcast (✉) will go to all the ports trying to identify the MAC address of this IP 192.168.0.2 hence we see the "target MAC Address 00:00:00:00:00  👇👇, but eventually 192.168.0.2 will provide its MAC address to 192.168.0.47
<img width="1631" height="374" alt="image" src="https://github.com/user-attachments/assets/fb093be7-8c23-461e-9659-d7ad007fed6f" />

* Now that this IP Address 192.168.0.2 finally respond to "ARP request" from 192.168.0.47, "192.168.0.2 providing its MAC address below" 👇👇
<img width="3083" height="1622" alt="image" src="https://github.com/user-attachments/assets/0b1c02f4-ced9-443f-aff4-e0804c388c2d" />

* 👇👇 As I continue in ARP filter in wireshark I get to see this message below about this IP Address 192.168.0.2 👇👇
<img width="2976" height="50" alt="image" src="https://github.com/user-attachments/assets/3f3fb337-f405-478f-a138-a99eb81a3ceb" />

* Now as I Continue to investigate the ARP reply of this malicious IP Address 192.168.0.2, It shows that IP 192.168.0.2 is using two MAC address. The first MAC identified was (00:00:1B:11:22:33), now with ARP poisoning the new MAC address conflicting is (00:00:1B:33:22:11)
<img width="3074" height="1609" alt="image" src="https://github.com/user-attachments/assets/befbac6c-cae7-4a2e-a308-50905dda5684" />

* As an analyst with an eye of attention to details, Wireshark under the OSI layer 3 warns the (network analyst/network administrator) of this conflict that is happening that needs this IP address to be investigated or to be immediate Containment 
<img width="3069" height="1748" alt="image" src="https://github.com/user-attachments/assets/ab219df3-0534-44a6-be75-084dc7d2f2f9" />

## 📖📝 Lesson learned
* ARP is the stateless protocol that lacks authentication, meaning that every device in a network will trust any ARP reply they receive
* Sometimes for ARP Poison to happen the hacker/attacker will want to intercept the traffic for credential harvesting, session cookies, session hijacking for protocols like port 80 that leaves everything in plaintext 
* 💡💡 if I were to solve this problem, I would perform "Port Security" that limits how many MAC addresses a switch port can learn and Focus strong on VLAN segmentation to shrink the broadcast domains so a poisoned segment cant reach the whole network

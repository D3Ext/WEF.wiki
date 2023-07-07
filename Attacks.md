## Deauthentication attack

It involves sending deauthentication frames to wireless devices, causing them to disconnect from the network.
These frames are a type of management frame in the Wi-Fi protocol, used for managing network connectivity. The deauthentication frame contains the spoofed source MAC address of the AP or authorized device, along with the MAC address of the target device.
When the target device receives the deauthentication frame, it interprets it as a request from the AP to disconnect. As a result, the device disconnects from the network

## Beacon Flood attack

This attack ***overwhelms the network with a high volume of malicious beacon frames***, disrupting its normal operation. Beacon frames are part of the 802.11 Wi-Fi protocol and are used by access points to announce their presence and provide network information to nearby devices.
The attacker initiates the attack by continuously transmitting a high volume of malicious beacon frames into the target area.
The target network and nearby devices receive the flood of malicious beacon frames, causing congestion and resource exhaustion. The excessive number of beacons can overload the Wi-Fi chipset of devices, leading to performance degradation and potential disconnections. However it rarely works

## Authentication DoS attack

The attacker initiates the DoS attack by flooding the target Wi-Fi network with a large volume of authentication frames. This is performed via different tools, mainly using ***mdk4***. As the APs resources become overwhelmed, it struggles to process legitimate authentication requests from genuine users. The AP may become slow, unresponsive, or even crash due to the excessive load caused by the attack. This could lead to a DoS (Denial of Services). Mitigating such attacks involves implementing various security measures, such as rate limiting the number of authentication requests per second, filtering and blocking suspicious traffic.

## WPA handshake capture attack

This isn't a wifi attack like the already mentioned ones. Especially because this technique consists of abusing the protocol itself to capture the handshakes when a legitimate device connects to the AP. It doesn't interact directly with the targeted AP since it doesn't send any request. Then the attacker could try to crack the handshake to obtain the AP password.

## PMKID attack

It's similar to the previous attack but it has some advantages. In this case the attacker ***doesn't need to wait until a legitimate client connects to the AP to generate a handshake***, because the PMKID handshake can be captured by the attackers without interacting with the clients. The PMKID handshake is captured with hcxdumptool and cracked later with ***hashcat***. Another advantage is that the handshake is smaller than a common WPA handshake so you can take less time. It's currently one of the most effective attacks

## Pixie Dust attack

It's a vulnerability found in the WPS (Wi-Fi Protected Setup) protocol. This attack takes advantage of a weakness in the generation of the public-private key pair during the authentication process. First of all the attacker finds the AP that have WPS enabled. If the AP uses weak PIN, the WPS protocol may inadvertently leak information that can be used to calculate the network's passphrase. In this attack you wouldn't have to crack anything as the password is retrieved in plain text

## Null Pin attack

It's a security vulnerability that targets the WPS feature of some Wi-Fi access points (APs). In a typical WPS setup, a user enters an 8-digit PIN on their device, which is then transmitted to the AP. The AP verifies the PIN and, if correct, grants access to the network. However, some APs have a flawed implementation where they accept an empty or null PIN as valid, thereby bypassing the security measures. Once the PIN is valid, it's the same as the Pixie Dust attack.

## Evil Twin attack

This attack involves creating a fake or malicious Wi-Fi network that appears to be a legitimate network. The attacker sets up a rogue access point with the same name (SSID) and similar characteristics as the legitimate network they want to impersonate, mainly using ***hostapd***. Once the victim has connected to the malicious AP, the attacker can perform various malicious actions. They may attempt to capture sensitive information such as login credentials, inject malicious code into web pages, redirect the victim to phishing sites, or perform man-in-the-middle attacks.

## WIDS Confusion attack

The WIDS (***Wireless Intrusion Detection System***) Confusion attack, implemented in the ***mdk4*** tool, is a technique used to confuse or disrupt WiFi-based Intrusion Detection Systems. It takes advantage of the way wireless networks operate and attempts to overwhelm or confuse the monitoring systems. ***The attack can manipulate network traffic to confuse the WIDS*** by generating large numbers of association and deauthentication frames, disrupting the normal operation of clients connecting to the network. This can cause the WIDS to trigger false alarms or miss real attacks due to the high volume of disruptive traffic.

## ChopChop attack

It's an attack used to exploit the weaknesses in the WEP encryption protocol. WEP was widely used in older Wi-Fi networks and is now considered highly insecure due to vulnerabilities that allow attackers to decrypt network traffic. In this case the attacker sends especially crafted frames to the AP (with some modified bits), then the attacker observes how it reacts and based on that, he/she obtain the password.

## CaffeLatte attack

The attacker focuses on capturing packets with weak IVs. The IV is a part of the WEP encryption process and is included in each packet to ensure unique encryption. Once the attacker has captured enough packets with weak IVs, they use specialized tools to perform an offline attack on the captured data. These tools can attempt to deduce the WEP encryption key by exploiting the weaknesses in the WEP algorithm.

## Replay attack



# Lab 3: Virtual Smart Home Network

## Goal

Build a small IoT network entirely in Packet Tracer: a central smart gateway, a laptop controller, and five devices that join over Wi-Fi, register with the gateway, and respond to an automation rule. Then test what happens when things go wrong.

## Design

| Device | Name | IP (DHCP) |
|---|---|---|
| Home Gateway | SmartGateway | `192.168.25.1/24` (static; DHCP pool starts at `.100`) |
| Laptop | NetworkController | `192.168.25.108` |
| Motion detector | MotionSensor | `192.168.25.101` |
| Smart lamp | SmartLamp | `192.168.25.102` |
| Smart fan | SmartFan | `192.168.25.104` |
| Smart door | SmartDoor | `192.168.25.105` |
| Webcam | SecurityCamera | `192.168.25.106` |

- **Wireless:** one SSID with **WPA2-Personal / AES**. The passphrase is a lab-only value and is not published here.
- **SmartGateway** is the Wi-Fi access point, the DHCP server, the IoT registration server, the web control panel, and the host of the automation rules.

![topology](images/topology.png)

## Build and verification

1. Connected the laptop over Wi-Fi, got an address by DHCP, and pinged the gateway (4/4 replies):

   ![ping](images/ping-gateway.png)

2. Connected each device to the SSID and **registered** it with the gateway. All five show up in the gateway's web control panel (`http://192.168.25.1`), where I could toggle the lamp and fan, lock/unlock the door, switch the camera, and read the motion sensor:

   ![devices](images/registered-devices.png)

3. Created an **automation rule**: *if MotionSensor is on (motion detected) then set SmartLamp to On.* Tested twice: the lamp turned on by itself both times.

   ![rule](images/automation-rule.png)

## Failure and security tests

| Test | Result |
|---|---|
| **Wrong Wi-Fi password** on SecurityCamera | Camera lost its wireless connection and IP address and dropped off the control panel |
| Correct password again | Camera reconnected, got a new DHCP address, and reappeared in the control panel |
| **SmartGateway powered off** | Control panel unavailable, couldn't control the lamp; the laptop and every smart device lost Wi-Fi (the gateway is also the access point) |
| Gateway restored | Devices reconnected |
| **Simulation mode**, simple PDU from laptop to gateway | Packet reached the gateway and returned with a green check; the other devices received copies of the broadcast frame and dropped them |

![pdu](images/simple-pdu-simulation.png)

## Takeaways

- **WPA2 with AES** means a device needs the passphrase to join *and* the traffic is encrypted over the air.
- **Registration is separate from connecting.** Wi-Fi gives a device an IP address; only registering with the gateway makes it visible and usable in rules.
- **The gateway is a single point of failure** (Wi-Fi, DHCP, control, and automation all live in one box). A real design would want redundancy and monitoring.

## Files

- [`pkt/Lab3_VirtualSmartNetwork.pkt`](pkt/Lab3_VirtualSmartNetwork.pkt) – the Packet Tracer project

> *Packet Tracer's `.pkt` file may embed the lab-only Wi-Fi passphrase. It is a throw-away simulation value, but remove the `.pkt` before publishing if you'd rather keep it private.*

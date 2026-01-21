# Home Network Segmentation & Security Lab

## Overview
This project documents a personal hands-on security lab where I configured and hardened a home network to better understand practical network segmentation and basic security controls.

The goal was to reduce attack surface by separating devices with different risk profiles and applying simple, realistic security measures.

---

## Objectives
- Understand how network segmentation reduces risk
- Separate trusted personal devices from guest and IoT devices
- Apply basic security hardening techniques in a real environment
- Gain practical insight into attack surface reduction

---

## Network Setup
- Configured separate Wi-Fi networks:
  - **Private network** for personal devices (laptop, phone)
  - **Guest / secondary network** for visitors and less-trusted devices
- Ensured isolation between networks so that devices on the guest network could not directly access the private network.

---

## Security Measures Applied
- Changed default router credentials
- Enabled strong Wi-Fi authentication (WPA2/WPA3 where supported)
- Updated router firmware to the latest version
- Restricted unnecessary access between network segments
- Disabled unused features to minimise exposure

---

## Threats Considered
- Unauthorised access via weak or default credentials
- Lateral movement from guest or IoT devices to personal devices
- Exploitation of outdated firmware
- Over-exposed network services

---

## Key Learning Outcomes
- Network segmentation is a practical and effective way to reduce attack surface
- Simple configuration changes can significantly improve security posture
- Security decisions often involve trade-offs between usability and protection
- Real-world security is about risk reduction rather than eliminating all risk

---

## Future Improvements
- Add basic logging or monitoring to observe network behaviour
- Experiment with firewall rules between network segments
- Explore more granular device-level controls

---

## Disclaimer
This project was conducted in a personal home environment for learning purposes only and does not represent enterprise-level security configuration.

📌 Project Overview

This project was built to understand how real-world Linux servers are monitored and protected against common attacks, and how the same concepts map to AWS cloud security.

The work was performed on Red Hat Enterprise Linux 9 running on VMware, with external traffic simulated from a Windows host.

🎯 Objectives

Learn different types of Linux logs under /var/log

Monitor logs in real time using tail and journalctl

Detect authentication failures and brute-force–style behavior

Configure and test firewall rules using firewalld (nftables)

Prove firewall enforcement using kernel REJECT logs

Understand AWS Security Group inbound & outbound rules

Map Linux firewall behavior to AWS cloud networking

🖥️ System Environment
Local Environment

OS: Red Hat Enterprise Linux 9 (64-bit)

Hypervisor: VMware Workstation 17 Player

Firewall: firewalld (nftables backend)

Logging: rsyslog + systemd journal

External Client

OS: Windows

Used to simulate external network attacks

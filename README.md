# Nmap Network Scanning

## 📌 Project Overview

This project demonstrates basic network reconnaissance and port scanning using Nmap in an authorized cybersecurity lab environment.

The objective is to understand how security professionals identify live hosts, open ports, running services, and potential security risks during the reconnaissance phase of a security assessment.

## 🎯 Objectives

- Understand network reconnaissance
- Identify live hosts
- Discover open ports
- Identify running services and versions
- Understand basic Nmap scanning techniques
- Document security assessment findings

## 🛠️ Tools & Technologies

- Kali Linux
- Nmap
- VMware
- Windows/Linux test machine

## 🧪 Lab Environment

### Attacker Machine

- OS: Kali Linux
- Tool: Nmap

### Target Machine

- OS: Windows/Linux
- Environment: Personal authorized lab

> All scanning was performed against systems owned by me or systems for which I had explicit authorization.

## 🔍 Nmap Commands

### 1. Basic Host Scan

```bash
nmap 192.168.1.10
nmap -sV 192.168.1.10
sudo nmap -O 192.168.1.10
sudo nmap -A 192.168.1.10

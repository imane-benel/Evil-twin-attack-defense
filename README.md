# Evil-twin-attack-defense

This project implements a detection and defense mechanism against Evil Twin Wi-Fi attacks using wireless monitoring techniques.

## Overview

An Evil Twin attack occurs when a malicious access point mimics a legitimate Wi-Fi network to intercept user traffic.

This project focuses on:

* Detecting rogue access points
* Identifying duplicate SSIDs with different BSSIDs
* Monitoring abnormal wireless behavior
* Triggering alerts for potential attacks

## Requirements

### Hardware

A Wi-Fi adapter that supports **monitor mode is required**.

Recommended adapters:

* Alfa AWUS036NHA
* Alfa AWUS036ACH

Note: Most built-in Wi-Fi cards do not support monitor mode reliably.

### Software

* Python 3.x
* Linux (Kali Linux or Ubuntu recommended)

## Installation

```bash id="p9k3l2"
git clone https://github.com/yourusername/Evil-twin-attack-defense.git
cd Evil-twin-attack-defense
pip install -r requirements.txt
```

## Usage

```bash id="w8d2f1"
sudo python3 scripts/detector.py
```

## Features

* Detection of duplicate SSIDs
* Identification of suspicious access points
* Real-time monitoring
* Basic defensive mechanisms



## Disclaimer

This project is intended for educational and ethical purposes only. Do not use it on networks without authorization.

## Author

Imane Benelfakir
Cybersecurity Student

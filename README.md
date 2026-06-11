# Wireshark Packet Analysis

## Overview

This project demonstrates packet capture and traffic analysis using Wireshark as part of the Alfido Tech Cybersecurity Internship.

The task focused on capturing and analyzing:

* DNS Traffic
* TCP Three-Way Handshake
* HTTP Requests and Responses
* TCP Analysis Flags

The captured traffic was analyzed to understand network communication and identify suspicious or malformed packets.

---

## Objective

* Capture live network traffic
* Analyze DNS communication
* Understand TCP connection establishment
* Inspect HTTP request and response packets
* Analyze TCP flags and packet behavior
* Identify unusual or malformed traffic

---

## Tools Used

| Tool        | Purpose                     |
| ----------- | --------------------------- |
| Wireshark   | Packet capture and analysis |
| Kali Linux  | Testing environment         |
| Web Browser | Generating network traffic  |

---

## Website Accessed

**http://example.com** — used to generate and analyze DNS, TCP, and HTTP traffic during packet capture.

---

## Protocols Captured

### 1. DNS Protocol

DNS packets were captured to observe how the client sends a request to the DNS server and receives the corresponding IP address for a domain.

#### Observation

* DNS successfully resolved the domain name into IPv4 and IPv6 addresses.

---

### 2. TCP Three-Way Handshake

TCP packets were analyzed to observe connection establishment between the client and server.

#### Handshake Process

1. SYN Packet sent from client
2. SYN-ACK Packet returned from server
3. ACK Packet sent by client

#### Observation

* The TCP connection was established successfully without errors.

---

### 3. HTTP Request and Response

HTTP traffic was captured after the TCP connection was established.

#### Observation

* Client sent an HTTP GET request
* Server responded with HTTP/1.1 200 OK
* Webpage content was successfully returned

---

## TCP Analysis Flags

The `tcp.analysis.flags` filter returned no packets because Wireshark did not detect:

* Retransmissions
* Duplicate ACKs
* Packet Loss
* Out-of-Order Packets

This indicates stable and normal network communication.

---

## Findings

* DNS resolution worked successfully
* TCP handshake established proper communication
* HTTP traffic showed successful request-response behavior
* No suspicious or malformed packets were detected
* Network communication appeared stable

---

## Learning Outcomes

This task improved practical understanding of:

* Packet Analysis
* Network Traffic Monitoring
* DNS Communication
* TCP/IP Networking
* HTTP Protocol Analysis
* Wireshark Filtering and Inspection

---

## Disclaimer

This analysis was performed in a safe learning environment for educational and cybersecurity training purposes only.

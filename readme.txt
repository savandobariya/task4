# 🔥 Task 4 – Setup and Use a Firewall (Windows)

## 📌 Internship: Cyber Security Internship
## 🎯 Objective:
Configure and test basic firewall rules to allow or block network traffic using Windows Firewall.

---

## 🛠 Tool Used
Windows Defender Firewall with Advanced Security

---

## 🧪 Steps Performed

### 1️⃣ Open Firewall Console
- Press `Win + R`
- Type `wf.msc`
- Opened **Inbound Rules**

📸 Screenshot: firewall_open.png

---

### 2️⃣ View Existing Rules
Checked all current inbound firewall rules.

📸 Screenshot: existing_rules.png

---

### 3️⃣ Create Rule to Block Port 23 (Telnet)
- Clicked **New Rule**
- Selected **Port**
- Selected **TCP**
- Entered Port: `23`
- Selected **Block the connection**
- Applied to All Profiles
- Rule Name: `Block Telnet Port 23`

📸 Screenshot: block_rule_created.png

---

### 4️⃣ Test the Rule
Opened Command Prompt and executed:

telnet localhost 23

Result:
Connecting To localhost...Could not open connection to the host, on port 23: Connect failed

This confirms that Port 23 is successfully blocked.

---

### 5️⃣ Remove the Test Rule
- Navigated to Inbound Rules
- Selected `Block Telnet Port 23`
- Clicked **Delete**
- Confirmed removal

📸 Screenshot: rule_deleted.png

---

## 🔐 How Firewall Filters Traffic

A firewall filters network traffic based on:
- IP Address
- Port Number
- Protocol (TCP/UDP)
- Connection State

It allows or blocks traffic based on predefined rules.

---

## ❓ Interview Questions

### 1️⃣ What is a Firewall?
A firewall is a network security system that monitors and controls incoming and outgoing traffic based on security rules.

### 2️⃣ Difference between Stateful and Stateless Firewall?

| Stateful Firewall | Stateless Firewall |
|-------------------|-------------------|
| Tracks connection state | Does not track state |
| More secure | Less secure |
| Remembers sessions | Checks packets individually |

### 3️⃣ What are Inbound and Outbound Rules?
- Inbound rules control incoming traffic.
- Outbound rules control outgoing traffic.

### 4️⃣ Why block Port 23?
Port 23 is used by Telnet, which transmits data in plain text and is insecure.

### 5️⃣ How does a Firewall improve security?
- Blocks unauthorized access
- Prevents cyber attacks
- Protects internal network

---

## ✅ Conclusion
Successfully configured and tested firewall rules using Windows Defender Firewall.  
Verified traffic blocking on Port 23 and restored system to original state.

---



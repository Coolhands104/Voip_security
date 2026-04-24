# Hybrid Blockchain-Based VoIP Call Verification System

## Overview

The **Hybrid Blockchain-Based VoIP Call Verification System** is designed to solve telecom billing disputes and prevent fraud by creating **tamper-proof, verifiable Call Detail Records (CDRs)**.

This system combines **VoIP call handling**, **blockchain immutability**, and **off-chain storage** to allow customers to independently verify call records through a **web portal**, ensuring transparency, security, and scalability for telecom providers.

---

## Objective

* Prevent telecom billing disputes and call record fraud
* Provide customers with independent call verification
* Ensure secure and tamper-proof CDR storage
* Maintain scalability for high call volumes
* Increase transparency in telecom billing systems

---

## Tech Stack

### VoIP Layer

* **Asterisk** – Handles VoIP calls and generates CDRs
* **Linphone** – SIP clients for testing calls

### Blockchain Layer

* **Ethereum (Ganache / Remix)** or **Hyperledger Fabric** – Stores hashed CDR metadata immutably

### Off-Chain Storage

* **PostgreSQL** or **IPFS** – Stores complete CDR details

### Middleware/API

* **Python**
* **FastAPI / Flask**
* **Web3.py**

Used to:

* Capture generated CDRs
* Hash call records using SHA-256
* Store hash on blockchain
* Serve data to frontend portal

### Frontend

* **React.js** or **HTML/CSS/JavaScript**

Used for:

* Customer verification portal
* Real-time status display
* Optional QR code/email verification alerts

---

## Workflow

### 1. Call Initiation

A VoIP call is initiated using **Linphone**, routed through the **Asterisk server**, which generates a CDR.

**Sample CDR:**

```yaml
Caller: 1001
Callee: 1002
Start: 10:05 AM
End: 10:10 AM
Duration: 5 min 13 sec
Cost: $0.15
```

---

### 2. CDR Processing

The middleware:

1. Receives the generated CDR
2. Hashes the CDR using **SHA-256**
3. Stores:

   * **Hash + metadata** on blockchain
   * **Full CDR** in PostgreSQL/IPFS

**Example Hash:**

```bash
0x5f4dcc3b5aa765d61d8327deb882cf99
```

---

### 3. Customer Verification

The customer accesses the verification portal, where:

* The blockchain hash is retrieved
* The off-chain CDR is rehashed
* Both hashes are compared

If they match:

```bash
Status: Verified / Tamper-proof
```

---

### 4. Tampering Detection

If someone modifies the off-chain CDR:

* Recalculated hash ≠ Blockchain hash
* Portal shows:

```bash
Alert: CDR mismatch detected
```

---

## System Architecture

```text
Linphone Client
      |
      v
Asterisk Server
      |
      v
Middleware (Python)
   |            |
   v            v
Blockchain    Off-chain DB/IPFS
(Hash only)   (Full CDR)
      |
      v
Customer Verification Portal
```

---

## Features

* Tamper-proof call record verification
* Blockchain-backed integrity checks
* Real-time customer verification portal
* Fraud/tampering detection
* Scalable hybrid storage architecture
* Transparent telecom billing validation

---

## Strengths

* **Industry Relevant:** Solves telecom fraud and billing disputes
* **Secure:** Immutable blockchain verification
* **Scalable:** Full data stored off-chain for efficiency
* **Transparent:** Customers verify call records directly
* **Extensible:** Can integrate AI-based fraud detection in future
* **Patent Potential:** Unique combination of VoIP + blockchain + verification portal

---

## Limitations

* Initial setup complexity is high
* Blockchain introduces additional latency
* Requires infrastructure for:

  * Asterisk
  * Blockchain
  * Middleware
  * Database
* Only hashes are stored on-chain (full CDR remains off-chain)

---

## Comparison with Traditional Systems

| Feature                | Traditional Telecom Systems | Proposed Hybrid Model       |
| ---------------------- | --------------------------- | --------------------------- |
| Data Storage           | Centralized DB              | Blockchain + Off-chain DB   |
| Integrity Verification | Manual audits               | Automatic hash verification |
| Customer Access        | Monthly bill only           | Real-time web verification  |
| Fraud Detection        | Reactive                    | Proactive                   |
| Tamper Resistance      | Vulnerable                  | Highly secure               |
| Scalability            | Limited                     | High                        |

---

## Performance Metrics

| Metric               | Expected Outcome  |
| -------------------- | ----------------- |
| Verification Latency | < 1 second        |
| Throughput           | 1000+ calls/day   |
| Tamper Detection     | 100%              |
| Scalability          | Millions of calls |

---

## Future Enhancements

* AI/ML-based fraud detection
* Smart contracts for inter-operator settlement
* Real-time alerts via email/SMS
* QR-code based customer verification
* Dashboard analytics for operators

---

## Conclusion

This project offers a **secure, scalable, and transparent telecom billing verification mechanism** using a hybrid blockchain approach.

By combining:

* **VoIP call management**
* **Blockchain immutability**
* **Off-chain scalable storage**
* **Customer verification portal**

the system creates a **tamper-proof telecom billing ecosystem** that improves trust, reduces fraud, and enhances customer transparency.

---

## Authors

**Project by:** Your Team Name
**Domain:** VoIP Security / Blockchain / Telecom Fraud Prevention

# secure-file-exchang
# Secure File Exchange with Intelligent Threat Detection

An academic prototype that demonstrates encrypted file sharing, signed access requests, access revocation with key rotation, and threat detection. The project includes an Arabic right-to-left web interface with a Security Center for reviewing audit events and alerts.

## Project Overview

The project addresses three questions:

- How can a file be stored and shared without giving the storage component access to its plaintext?
- How can the platform verify who authorized a share, who should receive it, and whether the request is still valid?
- How can the platform detect unusual activity, including activity performed by an account with valid access?

The design combines authenticated encryption, recipient-specific key wrapping, signed sharing requests, and behavioral monitoring.

## How It Works

1. **Encrypt and upload.** The sender's client generates a random AES-256 file key and encrypts the file using AES-GCM. The file identifier is included as additional authenticated data. The storage record contains the ciphertext, IV, metadata, and wrapped file keys.
2. **Create a sharing request.** The sender wraps the file key using the recipient's RSA-OAEP public key. The sender signs a request containing the file ID, sender and recipient IDs, wrapped file key, unique Message ID (MID), timestamp, and key version (KV). The signature uses RSA-PSS with SHA-256.
3. **Grant access.** The platform verifies the signature, file ownership, request freshness, MID, and key version before granting access.
4. **Open the shared file.** When processing a sharing request, the recipient's client verifies the signature, recipient identity, freshness, and MID. The platform checks current access permissions before serving the encrypted file and the current wrapped key. The recipient's client unwraps the key and verifies file integrity during decryption.
5. **Revoke access.** The owner can revoke a recipient's access. The file is re-encrypted with a new key, and the new key is wrapped for the remaining authorized users. Recipients can retain copies they downloaded before revocation.
6. **Monitor activity.** The platform records security events and analyzes them using rules and an Isolation Forest model. Alerts and their associated activity appear in the Security Center.

## Technology Stack

| Area | Technology |
| --- | --- |
| Backend and protocol | Python 3, `http.server` |
| Web interface | HTML, CSS, and JavaScript with Arabic RTL layout |
| File encryption | AES-256-GCM |
| Key wrapping | RSA-OAEP with RSA-3072 |
| Request signing | RSA-PSS with SHA-256 and a separate RSA-3072 signing key pair |
| Anomaly detection | scikit-learn Isolation Forest and NumPy |
| Evaluation and plots | pandas and Matplotlib |

## Getting Started

### Prerequisites

- Python 3 with `pip`
- A web browser

From the project root, install the dependencies:

```bash
python -m pip install cryptography scikit-learn numpy pandas matplotlib
```

Start the local server:

```bash
python server.py
```

Open the local URL shown in the terminal.

## Demo Walkthrough

Use a sample file and the provided demo accounts.

1. **Upload a file as Alice.** Open the Cloud Inspector to view the encrypted storage record.
2. **Share the file with Bob.** Switch to Bob and open the shared file to view the verification trace.
3. **Revoke access.** Revoke a recipient's permission and observe key rotation. A recipient who remains authorized can still open the file using the current wrapped key.
4. **Review security events.** Use the built-in simulator to generate events, then open the Security Center to inspect the timeline, alerts, and behavioral scores.

## Threat Detection

| Detector | What it monitors |
| --- | --- |
| **Rules** | Generates HIGH alerts for events such as invalid signatures, replay, and ciphertext tampering. Generates a MEDIUM alert when an account reaches three denied access attempts within 60 seconds. |
| **Isolation Forest** | Scores five-minute activity windows per account using features such as read volume, distinct files accessed, and recent failures. It can flag patterns such as unusually frequent reads by an account that already has valid access. |
| **Hybrid** | Raises an alert when either detector flags the activity. |

## Testing and Evaluation

Run the functional and security test suite from the project root:

```bash
python demo.py
```

The report documents **18 test scenarios**, including successful sharing, unauthorized downloads, signature verification failures, replay, ciphertext tampering, revocation, and suspicious activity alerts.

To repeat the detection evaluation across five random seeds:

```bash
cd evaluation
python run.py 5
```

### Reported Results

| Detector | Recall | False positive rate |
| --- | ---: | ---: |
| Rules | 28% | 0.0% |
| Isolation Forest | 76% | 2.0% |
| Hybrid | 80% | 2.0% |

These results measure detection on **simulated audit logs**. The reported **2.9 ms** for a complete 1 KB file exchange comes from a single-process benchmark that excludes network latency.

## Project Structure

| File or folder | Purpose |
| --- | --- |
| `server.py` | Local HTTP server and demo API |
| `index.html` | Arabic web interface and Security Center |
| `crypto_core.py` | File encryption, RSA key wrapping, and digital signatures |
| `protocol.py` | User and storage models, sharing, access checks, revocation, and auditing |
| `anomaly.py` | Activity features, Isolation Forest scoring, and behavioral alerts |
| `demo.py` | Functional and security scenarios and performance measurements |
| `evaluation/` | Log simulation, detection evaluation, and figure generation |

## Prototype Scope

The proposed deployment performs cryptographic operations on the user's device before upload. In the web prototype, the sender, recipient, and storage platform are simulated as objects within a single Python server process. The browser sends the original file to that process, which performs the cryptographic operations and holds the demo users' private keys. Browser-side cryptography and evaluation on real audit logs are future work.

## Team Contributions

- **Ghaidaa Said Algarni** — Protocol design, security analysis, report writing, and final report review and revision.
- **Anfal Talaat Alesawi** — System implementation, cryptographic components, web interface, and simulation.
- **Joory Abdulrahman Alharbi** — Background, related work, threat model, architecture overview, and final report review and revision.
- **Fajr Faisal Alzahrani** — Functional and security testing, performance evaluation, and threat detection evaluation.

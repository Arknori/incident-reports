# Phishing Unfolding - Incident Report

## Executive Summary

During this investigation, a phishing attack was observed in a simulated corporate environment. The goal was to follow the attack from the initial email interaction to what happened on the endpoint afterward.

The activity showed a typical phishing chain, starting with a malicious email and leading to PowerShell execution, suspicious DNS requests, and reverse shell communication. This suggests the attacker was trying to gain access to the system and maintain remote control.

---

## Incident Overview

The attack started with a phishing email sent to a user in the environment. The email was crafted to trick the user into clicking or opening malicious content.

After the user interacted with the email, we started seeing unusual behavior on the workstation, including:

- PowerShell being executed
- DNS requests that looked suspicious
- A reverse shell connection being established

From this point, it was clear the system had been compromised, at least at the endpoint level. The attacker was likely trying to run commands remotely and communicate with external infrastructure.

---

## Key Findings

### Initial Access
- Phishing email was the entry point
- User interaction triggered the infection chain

### Execution
- PowerShell was used to run malicious commands
- Some scripts were flagged as suspicious during analysis

### Command and Control
- Reverse shell connection was observed
- DNS queries to unusual/suspicious domains

---

## Indicators Observed

- Unexpected PowerShell execution
- Suspicious DNS traffic
- Reverse shell behavior
- Patterns consistent with phishing compromise

---

## MITRE ATT&CK Mapping

| Tactic              | Technique                 |
|---------------------|--------------------------|
| Initial Access      | Spearphishing Attachment |
| Execution           | PowerShell              |
| Command and Control | Fallback Channels        |
| Discovery           | Data from Local System   |

---

## Impact

If this had happened in a real environment, the possible impact could include:

- Credential theft
- Data exposure
- Malware installation
- Lateral movement inside the network
- Full system compromise

---

## Recommendations

- Improve email filtering and phishing protection
- Limit PowerShell usage where possible
- Monitor DNS requests more closely
- Use EDR for endpoint visibility
- Run regular phishing awareness training
- Keep an eye on outbound connections (possible C2)

---

## Conclusion

This incident shows how quickly a simple phishing email can escalate into a full compromise of a workstation.

The main takeaway is how important user awareness and endpoint monitoring are in stopping this kind of attack early.

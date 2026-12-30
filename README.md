# SOC Agent AI

**An AI agent that investigates security alerts like a level 1 SOC analyst. The AI proposes, a human decides.**

Final-year engineering project (TEK-UP, 2026) by **Ahmed Benmohamed**, cybersecurity engineer, Tunisia.

*Conception et développement d'un agent SOC analyste basé sur l'intelligence artificielle.*

![The AI finds a successful attack and cites its evidence](images/2-ai-investigation.png)

## The problem

SOC analysts receive too many alerts. For each one, they must answer the same questions: is it a
real attack, did it succeed, and what should we do? SOC Agent AI does this first investigation
in seconds, and shows the evidence behind its answer.

## How it works

```mermaid
flowchart TD
    A[Attack] --> B[Wazuh SIEM]
    B --> C[Sorting: rules + machine learning]
    C --> D[Ticket]
    D --> E[AI investigation with read-only tools]
    E --> F{L2 or L3 approves?}
    F -- yes --> G[Block the IP or isolate the machine]
    F -- no --> H[Rejected and logged]
```

The agent chooses which evidence to read: the alert, related alerts, running processes, network
connections, persistence and logins. Then it gives a verdict, cites its evidence and proposes an action.

## The same type of alert, two different answers

I sent web shell commands to my lab server in two tests. In the first, they went to a normal page and
nothing ran. In the second, they went to a test page that I had prepared, and they really ran.

| | Command did not run | Command really ran |
|---|---|---|
| Verdict | Real attack | Real attack |
| Did it succeed? | No sign that it succeeded | **It succeeded** |
| Evidence | No unusual process or file | A process started by the attacker |
| Proposed action | Block the IP | **Isolate the machine** |
| Time | 4.7 s | 18.7 s |

![The AI says that the attack did not succeed](images/4-attack-failed.png)

## A human decides

An L2 or L3 analyst approves or rejects the proposal. The action is then checked on the machine.

![The proposal approved by an L2 analyst](images/3-human-approval.png)

In the lab, the attacker could no longer reach the server after each approved action, and an L3
analyst could restore the isolated machine.

Two actions can run without approval. On a critical brute-force, web or malware alert, the agent
stops any shell that runs as the web server user. It can also block an address for 60 minutes, but only if the address
comes from the connection and not from log text, an analyst already approved a block in the same /24
network, and there were fewer than 5 automatic blocks in the last hour. In every other case, an analyst
decides.

## Live alerts

![The live alerts page](images/1-live-alerts.png)

## Safety by design

- The AI can only read. It cannot run a response.
- IP addresses, user names and passwords are masked before an investigation is sent to the AI service.
- A finding without collected evidence is removed.
- On the monitored machine, the agent has a fixed list of allowed commands, not full root access.
- Each analyst level has its own rights.

## Technologies

Python, Flask, Wazuh, OpenSearch, FortiGate, iptables, auditd, scikit-learn, Groq (gpt-oss-120b), MITRE ATT&CK

## Results and limits

- Tested in a lab with one monitored machine, not in a company.
- The machine learning model was trained from 424 real lab alerts. It scores 97.65% on similar
  alerts, but recognises only about 22 of 29 attack patterns that it has never seen. It only helps
  to sort alerts.
- Only the Wazuh connector was tested on a real system. The Microsoft Sentinel, Splunk, Elastic
  and QRadar connectors were tested with simulated replies.
- The AI can make mistakes. That is why a human approves its proposals.
- 62 automatic tests cover safety, the investigation and the connectors.

## Next steps

- A private AI model that runs inside the company, so that alerts do not leave it
- Phishing and Windows alerts
- A larger set of test cases to measure the AI investigation

## Code

The code is private and cannot be downloaded from this page.

**Do you want to see it, or do you need help with it?** Contact me first:
[send me a request here](https://github.com/ahmedbmohamed/soc-agent-ai/issues/new?title=Code%20request)
with your name, your company and why you need it. Requests on that page are public, so please do not
write private information there.

© 2026 Ahmed Benmohamed. All rights reserved. Please do not copy or reuse this content without my permission.

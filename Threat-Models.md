**Attack (Categories)**


1) External Infrastructure Failure (Indexers / APIs)

Description: Etherscan, centralized indexers, RPC providers, oracles fail.
Indicators (Pain signals): missing tx history, delayed confirmations, inconsistent balances across explorers.
Immediate mitigations: mark external as auxiliary → switch to on-chain probes / alternate indexers / own archive node.
Medium-term fixes: deploy redundant indexers, on-chain attestation fallback, cached proofs.
Automation: incident detector → auto-failover to local node + alert.

⸻

2) Smart Contract Exploit / Bug

Description: Reentrancy, logic bug, integer overflow, access-control bug, flash-loan drain.
Indicators: sudden fund outflows, abnormal gas patterns, failing tests in CI.
Immediate mitigations: emergency timelock pause (if available) / freeze module / multisig halt.
Medium-term fixes: emergency rollback plan, patch + audit, compensatory treasury plan.
Automation: watch contracts for invariant breaches; auto-emit on-chain “freeze intent” for human confirmation.

⸻

3) Governance Capture / Vote Manipulation

Description: Large holder or coordinated group pushes malicious proposal; bribed vote bots; snapshot spoofing.
Indicators: sudden vote concentration, new delegations, off-chain vote buying signals.
Immediate mitigations: require longer timelocks for high-risk proposals, enable emergency veto/quorum checks.
Medium-term fixes: proof-weighted voting, slashing for vote bribery, reputation decay for manipulators.
Automation: voting-analytics alerts for concentration thresholds.

⸻

4) Oracle Manipulation / Data Poisoning

Description: Price or state oracles are fed false data to trigger liquidation/treasury drains.
Indicators: price divergence between oracles and market, abnormal oracle tx patterns.
Immediate mitigations: oracle circuit-breaker, median-of-oracles fallback, delayed execution.
Medium-term fixes: diversify oracles, require on-chain attestations, stake-based oracle slashing.
Automation: cross-checker service that blocks sudden >X% deviations.

⸻

5) Economic Attacks (MEV, Flash Loans, Sybil)

Description: Economic vectors used to drain funds or manipulate governance.
Indicators: sudden flash loan activity, abnormal lending behavior, many small accounts voting.
Immediate mitigations: restrict high-leverage actions, add economic friction to critical flows.
Medium-term fixes: anti-Sybil proofs, gated contribution windows, required stake windows.
Automation: economic anomaly detector with auto-throttle.

⸻

6) Supply Chain / Dependency Compromise

Description: Compromised library, CI pipeline attack, compromised keyholder machine.
Indicators: unexpected build artifacts, new dependencies, CI secrets rotated or exfiltrated.
Immediate mitigations: revoke CI tokens, promote read-only audit mode, rotate keys.
Medium-term fixes: signed builds, reproducible builds, delegated minimal-privilege keys.
Automation: SBOM + dependency-scan → block PRs with risky deps.

⸻

7) Social / Reputation Attack (FUD, Media Manipulation)

Description: False narratives to erode community trust or trigger panic withdrawals.
Indicators: coordinated social posts, deepfakes, sudden negative press spike.
Immediate mitigations: publish verified on-chain facts, community AMAs, slow withdrawals if necessary.
Medium-term fixes: trusted public attestations, structured comms protocol, legal readiness.
Automation: sentiment monitor + verified fact-pusher bot.

⸻

8) AI-Specific Threats (Pain-Logic / Model Abuse)

Description: Poisoning Pain-Logic, model extraction/leak, adversarial inputs causing harmful agent behavior, reward-gaming.
Indicators: unexpected agent proposals, repeated exploitative suggestions, model drift.
Immediate mitigations: sandbox agents, revoke agent privileges, revert to conservative policy model.
Medium-term fixes: model provenance, verifiable training data, reward-alignment audits, red-team ML.
Automation: model-behavior monitor, anomaly score → quarantine agent.

⸻

9) Privacy & Data Leakage

Description: Leakage of PII or sensitive off-chain attestations used in governance.
Indicators: public leak, unexpected read/access logs.
Immediate mitigations: rotate credentials, notify affected parties, freeze related attestations.
Medium-term fixes: differential privacy, encrypted attestations, minimal disclosure patterns.
Automation: DLP tools and on-chain privacy proofs.

⸻

10) Legal / Regulatory Risk

Description: Court orders, sanctions, regulator intervention that risk asset freezes or platform shutdown.
Indicators: legal threats, KYC/AML pressure, banking de-routes.
Immediate mitigations: legal counsel activation, contingency governance to relocate treasury or adjust flows.
Medium-term fixes: jurisdictional diversification, compliant on-ramps, legal-first architecture.
Automation: legal signal tracker + advisory alerts (human-in-loop).

⸻

Incident Lifecycle (playbook — short & executable)
	1.	Detect (automated)
	•	Observability triggers: invariant breach, gas spike, economic anomaly, agent drift.
	2.	Triage (human)
	•	Quick classify: severity S0–S3 (S0 = emergency funds drain).
	•	Assign Incident Lead & War Room.
	3.	Contain
	•	timelock pause / multisig freeze / emergency circuit-breaker / agent quarantine.
	4.	Remediate
	•	patch contracts, revert state if safe, execute compensation plan.
	5.	Recover
	•	validate integrity, re-open services in phased manner, publish audit trail.
	6.	Learn
	•	post-incident report, update pain-signals, add tests, adjust governance rules.

Rule of thumb: contain first, blame later. Evidence-first issuance applies to incident response too.

⸻

Monitoring & Observability Checklist
	•	On-chain probes for critical invariants (balances, supply, timelock state).
	•	Multi-oracle cross-checker for price/state.
	•	RPC / indexer health monitors with automatic fallback.
	•	Agent behavior telemetry: proposal rate, acceptance rate, reward patterns.
	•	Economic monitors: TVL movements, flash loan spikes, gas anomalies.
	•	CI/CD signing + SBOM for supply-chain protection.
	•	Social listening for coordinated FUD.
	•	Model telemetry for ML drift and adversarial input detection.

SLO examples
	•	Indexer divergence detection within 60s.
	•	Flash-loan anomaly alert within 30s.
	•	Timelock execution integrity 100% (proof of execution on-chain).
	•	Detection → triage time < 5 minutes for S0 incidents.

⸻

Testing & Assurance (must-do list)
	•	Chaos engineering: simulate oracle failures, indexer downtime, RPC stalls.
	•	Red-team exercises: economic attack, governance capture, supply-chain compromise.
	•	Tabletop drills: War Room roleplay for S0–S1 incidents.
	•	ML red-team: data poisoning, reward-gaming scenarios.
	•	Continuous fuzzing: contract fuzz tests + formal verification where possible.
	•	Audit cadence: security audit pre-release + annual audits + bug-bounty.

⸻

Mapping Threat → Governance Response (quick matrix)
	•	External infra failure → Monitoring agents trigger emergency fallback → proposal: enable on-chain fallback + treasury contingency.
	•	Smart contract exploit → Timelock pause + multisig emergency → proposal: patch + compensation.
	•	Governance capture → Enforce extended timelock + invoke reputation-slash → emergency review.
	•	Oracle manipulation → Circuit-breaker → freeze liquidations → multisig review.
	•	AI model drift → Quarantine agent → switch to conservative policy model → retrain with vetted data.

⸻

Short Playbooks (paste-ready)

Playbook: Etherscan / Indexer Outage
	1.	Confirm divergence via multiple probes.
	2.	Announce incident on official channels (verified on-chain link).
	3.	Switch critical views to local node + cached proofs.
	4.	If treasury ops pending → delay execution until confirmations from canonical node.
	5.	Post-mortem: add indexer redundancy + on-chain anchor points.

Playbook: Suspected Exploit
	1.	Pause protocols (timelock/multisig).
	2.	Snapshot state; broadcast frozen state to community.
	3.	Engage auditors; initiate emergency PR with patch.
	4.	If funds drained → prepare compensation plan & recovery proposal.

Playbook: Governance Attack
	1.	Lock high-impact proposals (extended timelock).
	2.	Activate manual review committee (pre-authorized in governance rules).
	3.	If bribery suspected → mark votes for forensic review & propose slashing.

⸻

Implementation notes (practical)
	•	Design for graceful degradation. Critical capabilities must survive partial network loss.
	•	Automate the easy stuff; human the hard stuff. Alerts auto-contain; humans decide high-risk remediations.
	•	Document everything on-chain. Incident records, freeze intents, remediation transactions — all on-chain attestations.
	•	Encode incident workflows as on-chain playbooks where possible (timelock + required multisig confirmations).

⸻

Next steps (suggested wiki pages / artifacts to create now)
	1.	Threat Models — Incident Templates (concrete YAML/MD playbooks for the common incidents above).
	2.	Observability Runbook (list of probes, dashboards, alert thresholds).
	3.	Red-Team Plan (annual schedule + metrics).
	4.	Agent Safety Spec (ML-specific guardrails, model provenance, reward alignment).

⸻

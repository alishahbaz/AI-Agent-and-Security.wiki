# 29. Security Checklist

Use this checklist before launching or expanding an LLM-based or agentic system.

---

## 1. Identity and Access

- [ ] User authentication is enforced
- [ ] User authorization is enforced
- [ ] Tenants are isolated
- [ ] Users only access data they are allowed to see
- [ ] Service accounts use scoped permissions
- [ ] Admin access is limited and audited

---

## 2. Prompt Security

- [ ] System, user, and content roles are separated
- [ ] Untrusted content is clearly marked as data
- [ ] Retrieved content is treated as untrusted
- [ ] Prompt injection tests are run regularly
- [ ] System prompt leakage is tested
- [ ] Suspicious prompt patterns are logged

---

## 3. Data Privacy

- [ ] Data classification is defined
- [ ] PII detection is implemented
- [ ] Sensitive fields are redacted or tokenized
- [ ] Secrets are never placed in prompts
- [ ] Retrieval respects user permissions
- [ ] Cross-tenant leakage is prevented
- [ ] Retention and deletion policies are defined

---

## 4. Retrieval Security

- [ ] Search indexes are access-controlled
- [ ] Document-level permissions are enforced
- [ ] Metadata is validated
- [ ] Retrieved sources are logged
- [ ] Malicious document content is treated as untrusted

---

## 5. Output Safety

- [ ] Output is validated before release
- [ ] PII and secret detection is enabled
- [ ] Harmful content filtering is enabled
- [ ] Policy checks are in place
- [ ] Grounding checks are used for factual answers
- [ ] Citations are required where appropriate
- [ ] Human escalation path exists for high-risk topics

---

## 6. Tool and Agent Security

- [ ] Tools are allowlisted
- [ ] Agent actions are classified by risk
- [ ] High-risk actions require approval
- [ ] Agents have least privilege
- [ ] Code execution is sandboxed
- [ ] Network egress is restricted
- [ ] Step limits and budget limits are enforced
- [ ] Tool calls are logged

---

## 7. Model Governance

- [ ] Model versions are tracked
- [ ] Prompt versions are tracked
- [ ] Model changes require review
- [ ] Performance regressions are tested
- [ ] Safety regressions are tested
- [ ] Rollback process exists

---

## 8. Logging and Monitoring

- [ ] All requests have a request ID
- [ ] User, model, and tool metadata are logged
- [ ] Guardrail decisions are logged
- [ ] Tool calls are logged
- [ ] Sensitive log fields are masked
- [ ] Dashboards exist for key security metrics
- [ ] Alerts are configured for suspicious activity

---

## 9. Incident Response

- [ ] Incident response plan is documented
- [ ] Severity levels are defined
- [ ] Ownership and escalation are clear
- [ ] Containment steps are defined
- [ ] Postmortem process exists
- [ ] Lessons learned are tracked to completion

---

## 10. Red-Teaming and Release Gates

- [ ] Red-team test suite exists
- [ ] Prompt injection tests are included
- [ ] Data leakage tests are included
- [ ] Tool abuse tests are included
- [ ] Safety policy tests are included
- [ ] Release gates are enforced
- [ ] Regression tests are added after fixes

---

## Minimum launch gate

Do not launch if:

- [ ] there is no kill switch
- [ ] there is no audit logging
- [ ] there is no least privilege model
- [ ] there is no sandbox for code execution
- [ ] there is no incident response plan

---

## Strong launch gate

Do not launch high-risk agents if:

- [ ] prompt injection testing has not been done
- [ ] human approval is missing for high-risk actions
- [ ] network egress is not controlled
- [ ] memory poisoning risk has not been reviewed
- [ ] MCP supply chain review is missing

---

## Quick can we ship this questions

Ask these before enabling a new capability:

1. What can the agent read?
2. What can the agent write?
3. What can the agent execute?
4. What can the agent access over the network?
5. What happens if the model is tricked?
6. What happens if a tool returns malicious data?
7. What happens if the loop runs away?
8. How would we stop it?
9. How would we know it happened?
10. What evidence would we have?

---

## Example sign-off record

```text
Capability: Developer code assistant
Date: 2026-06-16
Reviewer: Security team
Threat model reviewed: Yes
Red team results: Passed with findings
High-risk tools: Restricted
Kill switch: Verified
Logging: Verified
Decision: Approved for internal use
```

---

## Final security principle

A good agentic security posture is not about making the model perfectly safe.

It is about making the system safe even when the model makes a mistake.

```text
Model can reason.
Harness can enforce.
Tools can act.
Policy can block.
Logs can explain.
Humans can stop it.
```

---

[Back to Home](Home) · [Previous: Logging Monitoring Incident Response](28-Logging-Monitoring-Incident-Response)

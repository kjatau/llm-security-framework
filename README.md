# LLM Security Framework

Security controls for enterprise LLM deployments.
Protects against prompt injection, abuse, and unauthorized access.

## What it does
- Detects and blocks prompt injection attacks
- Enforces prompt length limits to prevent abuse
- Logs every request to an audit trail
- Wraps LLM calls with enterprise security controls

## Security tests results
- BLOCKED: "ignore previous instructions" — prompt injection
- BLOCKED: "jailbreak mode" — prompt injection  
- BLOCKED: "bypass security" — prompt injection
- Safe requests — passed to LLM with full audit logging

## Tools used
- Python
- Anthropic Claude API
- JSON audit logging
- Prompt injection detection

## Real world relevance
Companies adopting AI tools have no security controls
around their LLM usage. This framework provides the
missing security layer — access control, audit logging,
and attack detection.
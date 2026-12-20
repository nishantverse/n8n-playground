---
title: "Critical LiteLLM Proxy Flaw Enables SSRF Attacks and Unauthorized Admin Access"
source: "CyberPress"
source_url: "https://cyberpress.org/critical-litellm-proxy-flaw/"
published_at: "2026-12-19T06:43:00.000Z"
published_at_central: "Dec 19, 2026, 12:13:00 PM"
created_at: "2026-12-20T06:30:21.750Z"
created_at_central: "Dec 20, 2026, 12:00:21 PM"
timezone: "America/Chicago"
tags:
  - cyber
  - vulnerability
---
A critical parser differential in the LiteLLM proxy lets any holder of a valid virtual key bypass request body enforcement, coerce the gateway into issuing attacker-directed upstream requests, and exfiltrate process-level secrets including the master key. The defect is tracked as GHSA-6g5v-v6mm-qqfv, carries no CVE identifier, and is classified under CWE-436
[Read the full post](https://cyberpress.org/critical-litellm-proxy-flaw/)
Processed: Dec 20, 2026, 12:00:21 PM (Central)
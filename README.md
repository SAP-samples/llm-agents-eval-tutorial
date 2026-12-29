# KDD 2025 Tutorial: Evaluation & Benchmarking of LLM Agents

---

## 📄 Abstract

The rise of LLM-based agents has opened new frontiers in AI applications, yet evaluating these agents remains a complex and underdeveloped area. This tutorial provides a systematic survey of the field of LLM agent evaluation, introducing a two-dimensional taxonomy that organizes existing work along:
- **Evaluation objectives** (what to evaluate): agent behavior, capabilities, reliability, safety
- **Evaluation process** (how to evaluate): interaction modes, datasets and benchmarks, metric computation methods, and tooling

In addition, we highlight enterprise-specific challenges, such as role-based access, the need for reliability guarantees, dynamic and long-horizon interactions, and compliance. Finally, we discuss future research directions toward holistic, more realistic, and scalable evaluation of LLM agents.

You can read the pre-print [here](https://arxiv.org/abs/2507.21504).

---

## 🎯 Target Audience

This tutorial is designed for applied and industry data scientists, machine learning engineers, and enterprise AI practitioners who build or deploy LLM-based agents in production systems. It is also relevant for academic researchers studying evaluation methodologies, multi-agent systems, and trustworthy language models. Participants will gain a systematic evaluation framework, practical hands-on code examples, and insights into real-world deployment challenges.

---

## 🗂️ Tutorial Agenda

- **Introduction (5 min)**
  - Motivation and tutorial goals
- **Taxonomy Overview (5 min)**
  - What to evaluate and how to evaluate
- **Evaluation Process (25 min)**
  - Interaction modes
  - Evaluation data
  - Metric computation methods
  - Evaluation tooling
  - Evaluation contexts
- **Evaluation Objectives (90 min)**
  - Agent Behavior
  - Agent Capabilities
  - Reliability
  - Safety & Alignment
- **Enterprise-Specific Challenges (20 min)**
  - Access control
  - Reliability guarantees
  - Dynamic & long-horizon interactions
  - Policy and compliance
- **Future Directions (5 min)**
  - Holistic frameworks
  - Scalable evaluation
  - Realistic enterprise settings
  - Time & cost bounded protocols

---

## 🔐 Setup & Security Best Practices

### 1. Install Dependencies

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure Credentials Safely (BYOK / Scoped Workshop Tokens)

- **Do not share static API keys publicly.** Use your own Azure OpenAI deployment (Bring Your Own Key) or, for instructor-led workshops, issue short-lived, per-attendee scoped tokens behind an authenticated workshop API gateway/proxy.
- Prefer OS environment variables, a secret manager, or Azure Managed Identity over plaintext files.
- If using a local `.env` file, copy `.env.example` to `.env`, set your values, restrict permissions (`chmod 600 .env` on macOS/Linux), and never commit `.env` (it is ignored via `.gitignore`).

### 3. Rate Limiting, Quotas & Data Privacy

- **Prevent Quota Exhaustion:** Enforce per-attendee RPM/TPM rate limits, token quotas, and budget caps on your Azure OpenAI endpoint or API gateway (e.g., Azure API Management). The notebook also enforces client-side rate limits, session call budgets, `max_tokens`, timeouts, and agent recursion limits.
- **Do Not Send Sensitive Data or PII:** Never submit confidential, proprietary, or personally identifiable information (PII) to cloud LLM endpoints. The notebook includes an automated pre-send PII/secret screening check before invoking the LLM.

### 4. Secure Local Evaluation Log Viewing

Inspect AI `.eval` logs are unencrypted and contain full prompt and tool-call traces; `logs/` and `*.eval` are gitignored and should never be committed to a public repository. When inspecting results locally, always bind `inspect view` exclusively to loopback (`127.0.0.1`):

```bash
inspect view --host 127.0.0.1 --port 7575
```

Never bind `inspect view` to `0.0.0.0` or expose port `7575` on an untrusted network, as it does not provide authentication.

---

## 👩‍💻 Authors

- **Mahmoud Mohammadi** — SAP Labs 
  *Mahmoud is a Senior AI Scientist at SAP, where his research focuses on business foundation models and agentic AI, including graph foundation models, LLM integration, and the evaluation of intelligent agents. He also has expertise in Generative Adversarial Networks (GANs) and multimodal AI systems. Previously, Mahmoud worked at Microsoft, where he contributed to developing client-side deep learning models for Windows. He holds a Ph.D. in Computer Science form university of North Carolina at Charlotte.*  
  [mahmoud.mohammadi@sap.com](mailto:mahmoud.mohammadi@sap.com)

- **Yipeng Li** — SAP Labs, Bellevue, WA, USA  
  *Yipeng Li is a Data Scientist Expert at SAP, leading research and development in agentic AI. His work focuses on single and multi-agent systems, quality assessment, and enabling internal AI research and development through common platforms.*  
  [yipeng.li@sap.com](mailto:yipeng.li@sap.com)

- **Jane Lo** — SAP Labs, Palo Alto, CA, USA  
  *Jane Lo is an AI Scientist at SAP, focusing on the research and development of agentic AI. She has worked on several projects in the field, focusing on the integration of enterprise tools, data, and private knowledge with agentic systems across a wide range of conversational and autonomous use cases.*  
  [jane.lo@sap.com](mailto:jane.lo@sap.com)

- **Wendy Yip** — SAP Labs, Palo Alto, CA, USA  
  *Wendy is a Senior Data Scientist in SAP and has a background in astrophysics and spent time on machine learning \& data-intensive science research at Johns Hopkins University.*  
  [wendy.yip@sap.com](mailto:wendy.yip@sap.com)

---

## License

Copyright (c) 2026 SAP SE or an SAP affiliate company. All rights reserved. This project is licensed under the Apache Software License, version 2.0, except as noted otherwise in the [LICENSE](LICENSE) file.

---


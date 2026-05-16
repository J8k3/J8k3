# Jacob Marks

**Senior Engineering Leader | Payment Cryptography | Distributed Systems | ex-AWS**

I build and scale security-critical, regulated infrastructure where correctness, compliance, and availability are non-negotiable. Most recently I led the architecture and launch of **AWS Payment Cryptography**, a globally deployed, hardware-backed cryptographic service, taking it from ambiguous customer input to production under strict PCI and regulatory constraints.

I operate at the boundary between deep technical design and durable execution: defining systems, authoring threat models, governing hardware and software designs, and building the operational practices that hold up over time. I stay hands-on in critical paths and set technical direction that scales beyond my direct involvement.

Currently targeting **Director of Engineering, VP Engineering, or senior IC roles** in fintech, payments, and security-critical infrastructure.

📄 [Blog & Website](https://www.jacobmarks.com) · 💼 [LinkedIn](https://www.linkedin.com/in/jacobmarks)

---

## 🔧 Active Projects

### CyberChef Payments
**[J8k3/CyberChef](https://github.com/J8k3/CyberChef)**, *AI-assisted development*

A fork of GCHQ's CyberChef extended with structured payment cryptography tooling for engineering, debugging, and interoperability work in regulated payment environments.

If you've done engineering, debugging, or interoperability work in payments, you know how much time goes into testing payment schemes and data structures. Often you don't need a live HSM. You just need to inspect, parse, validate, or construct a structure and see what's going on. That's the gap this fills.

**Current capabilities:**
- TR-31 key block parsing and encoding
- Key metadata inspection and structural validation
- Deterministic, test-vector-driven transformations for offline analysis

🌐 [Live hosted demo](https://www.jacobmarks.com). All operations are explicit, inspectable, and composable. Fully client-side, nothing leaves your browser.

### AWS Payment Cryptography HSM Proxy
**[J8k3/aws-payment-cryptography-hsm-proxy](https://github.com/J8k3/aws-payment-cryptography-hsm-proxy)**, *AI-assisted development*

A local proxy that exposes AWS Payment Cryptography through a traditional HSM-style interface, letting existing payment tooling, test harnesses, and integrations work against APC without rewriting against the AWS SDK. Useful for migration work and interoperability testing from environments that already speak HSM idioms.

### AWS Payment Cryptography MCP
**[J8k3/aws-payment-cryptography-mcp](https://github.com/J8k3/aws-payment-cryptography-mcp)**, *AI-assisted development*

A Model Context Protocol server for AWS Payment Cryptography. Companion to the HSM proxy. Exposes APC operations as MCP tools so LLM-driven agents and assistants can perform structured payment cryptography work with proper boundaries.

---

## 🏗️ Engineering Background

### AWS Payment Cryptography (2021–2026)
Led the definition, architecture, and launch of a globally deployed, hardware-backed cryptography-as-a-service platform, a first of its kind in the cloud.

- Authored the foundational threat model and security posture from early customer input through launch and steady-state
- Defined and governed control-plane, data-plane, and hardware designs, maintaining system coherence through technical review
- Established operational and observability practices focused on customer impact and failure modes
- Introduced daily HSM fleet health evaluation, reducing unsellable capacity from ~10% toward ~5%
- Established hardware-backed design patterns later reused across related cryptographic services

### EC2 Core Platform (2018–2021)
Owned core EC2 platform services and led architectural improvements at massive scale.

- Led architectural separation of telemetry and billing systems supporting hundreds of petabytes of customer data
- Owned platform-level reliability and cost tradeoffs across core EC2 infrastructure during periods of rapid scale

### Defense & National Security (Booz Allen Hamilton, 2008–2016)
Progressed from hands-on engineer into technical and program leadership on systems operating under security and compliance constraints.

---

## 🛠️ Technical Depth

- **Languages:** C# / .NET (primary), Javascript, Python, Rust
- **Domains:** Payment cryptography, HSM/PCI compliance, distributed systems, key management, cloud infrastructure
- **Security:** Threat modeling, PCI-DSS, NIST/DoD ATO, hardware security modules
- **Leadership:** Multi-team engineering orgs, technical direction, engineering management

---

## 📁 Other Projects

- **[aws-ms-deploy-assistant](https://github.com/awslabs/aws-ms-deploy-assistant)**, AWS Labs project (contributions under legacy account [@J8K3-zz](https://github.com/J8K3-zz))
- **[LightningPDF](https://github.com/J8k3/LightningPDF)**, fast-loading PDF viewer with merge, rotate, and reorder features; built for speed when reviewing large document volumes (C#)
- **[document-sorter](https://github.com/J8k3/document-sorter)**, PDF document classifier that automatically organizes scanned documents into folders based on keyword matching rules (C#)
- **[awssescredgen](https://github.com/J8k3/awssescredgen)**, CLI tooling for AWS SES credential generation (C#)
- **[speventreceiverman](https://github.com/J8k3/speventreceiverman)**, utility for SharePoint event receiver management (C#)

> **Note on GitHub accounts:** Due to a legacy account recovery issue, my original profile was renamed by GitHub. Current active account: [@J8k3](https://github.com/J8k3). Historical contributions: [@J8K3-zz](https://github.com/J8K3-zz).

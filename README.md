# 1sh1ro

**Systems Security · Fuzzing · Web3 · AI Agents**

I'm a master's student in **Electronic Information at Tianjin University**, with a background in cyberspace security. I work on software security, particularly where **operating systems, fuzzing, and program analysis** meet.

My current focus is understanding how low-level systems fail: reproducing kernel bugs, tracing them to their root causes, and turning findings into fixes or better testing approaches. I also explore **smart-contract security** and how LLMs and agents can assist with auditing, testing, and security research.

### Areas of interest

- **Kernel & filesystem security** — Linux and Rust-based operating systems, filesystem fuzzing, memory-safety issues, permission semantics, and syscall behavior.
- **Web3 security** — Solidity contract analysis, vulnerability detection, property-based fuzzing, and LLM-assisted auditing.
- **AI & agent engineering** — security evaluation of agent tools, automated analysis workflows, and practical LLM infrastructure.

### Open-source work

I contribute bug reports and patches to upstream systems projects:

- **[Asterinas](https://github.com/asterinas/asterinas/pulls?q=is%3Apr+author%3A1sh1ro)** — authored merged fixes for ownership changes, sticky-bit enforcement, and supplementary-group permission checks.
- **Linux kernel** — [reported an NTFS bug credited in a mainline fix](https://github.com/torvalds/linux/commit/9365c4a1357e2a5d7f1aff140429028ad292161f), and submitted [HFS filesystem patches reviewed and tested upstream](https://lkml.iu.edu/2610.2/12021.html).

I care about small, reproducible bug reports, regression tests, and patches that preserve expected system behavior.

### CVEs

- **[CVE-2026-139134](https://www.cve.org/CVERecord?id=CVE-2026-139134)** — Linux kernel MCTP: SKB memory leak
- **[CVE-2026-139166](https://www.cve.org/CVERecord?id=CVE-2026-139166)** — Linux kernel Devlink: snapshot ID reference-count leak
- **[CVE-2026-139257](https://www.cve.org/CVERecord?id=CVE-2026-139257)** — Linux kernel NTFS: NULL pointer dereference

### Selected public projects

- **[web3scan](https://github.com/1sh1ro/web3scan)** — an AI-assisted smart-contract vulnerability scanning tool.
- **[llm4echidna](https://github.com/1sh1ro/llm4echidna)** — exploring LLM-generated invariants and Echidna-based smart-contract fuzzing.
- **[skills-security-benchmark](https://github.com/1sh1ro/skills-security-benchmark)** — a curated research corpus for agent/tool-use security evaluation.
- **[crypto-market-skills](https://github.com/1sh1ro/crypto-market-skills)** — composable agent skills for crypto-market data and research workflows.
- **[AI API directory](https://github.com/1sh1ro/ai-api-zhongzhuan)** — an open directory of AI API services and pricing references.

---

**Education:** M.S., Electronic Information (in progress) · B.E., Cyberspace Security  
**Contact:** [yangxinmeng@tju.edu.cn](mailto:yangxinmeng@tju.edu.cn)

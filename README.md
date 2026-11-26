## Hey💡

**I build adversarial experiments and deterministic guardrails to stress test where LLMs, multi-agent pipelines, and cyber physical systems break, then publish the traces so others can harden theirs.**

  - 📝 **Research Note:** Models don't just drift globally; they can break inside a narrow domain while looking mostly normal everywhere else. This technical note maps that localized persona collapse and demonstrates a boundary probe that catches it — [Read on LinkedIn](https://www.linkedin.com/posts/tenesae_draft-localized-domain-collapse-in-small-ugcPost-7490447732814438401-4gSJ/).

  - 💻 **Other selected posts:**

- 🔀  **Agentic Mesh PoC:** Built an event-driven multi-agent pipeline on Redis Streams with a modular summarizer plugin that tags every step with producer provenance and flags suspicious inputs into a human approval queue before they propagate downstream — [Read on LinkedIn](https://www.linkedin.com/pulse/eventdriven-agentic-mesh-how-i-wired-redis-streams-agents-ellis-6n6pc/).

- ⚖️ **Constraint Engineering Technical Trade Offs:**
Breaks down how strict token ceilings and tight VRAM expose silent truncation when models stay verbose, trading off KV cache speed, sampling variance, and monolithic passes for deterministic decoding, allocator hygiene, and short multi-pass batches — [Read on LinkedIn](https://www.linkedin.com/posts/tenesae_llm-llmtesting-govconai-share-7487733622972682240-hgjM/).

Here is a quick visual sketch for helping to determine cost vs. reasoning quality.

 <img width="380" alt="The AI Reasoning Cost Tradeoff" src="https://github.com/user-attachments/assets/320365b4-df3f-4581-a555-a074c48ed148" />
 

  - ⚡ Fun fact: Per MITRE's CVE Program and NIST's National Vulnerability Database (NVD) over 100,000 CVEs have been published, greatly impacted by AI – so naturally I focus on finding number 100,001.


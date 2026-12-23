# leo-browser-guardrails

**Zero-dependency client-side AI guardrails for browser Web Workers: Zero-Leakage PII redaction, prompt-injection defense, post-validation chunk merging, and LLM hallucination blocking.**

Part of the [Leo Consumer Guardian](https://github.com) Open Agentic Web 0.3 ecosystem.

---

## Core Modules

* **`PIIVaultRedactor` (`pii_redactor.js`):** Local browser PII tokenization (`[PERSON_1]`, `[ID_1]`, `[EMAIL_1]`, `[PHONE_1]`, `[ADDRESS_1]`) with deterministic entity caching (`Map`) across multi-page documents so identical entities always map to the same token.
* **`PromptInjectionShield` (`injection_shield.js`):** Scans and strips hidden adversarial instructions before LLM inference.
* **`EvidenceValidator` (`evidence_validator.js`):** Verifies LLM-extracted quotes verbatim against redacted source pages, rejecting unverified hallucinations.
* **`ChunkMerger` (`chunk_merger.js`):** Post-validation (`mergeVerified`) aggregation of numeric and boolean facts across overlapping document chunks.
* **`RulesEngine` (`rules_engine.js`):** Deterministic risk scoring and counter-clause generation.

## Running Tests

    node --test tests/*.test.js

## License

MIT

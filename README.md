# SAAP Citation Gate

An offline work sample by Siva Dheeraj for SAAP Technologies' Full Stack Developer Intern application.

SAAP describes AI product development around business workflows and LLM integration: https://saap.co.in/services/ai . This prototype explores one narrow quality check before returning an answer: does it cite retrieved records, and does it overlap their text?

## Run

Download `index.html` and open it in a browser. No install, API key, server, or external dependency. Ask a question, retrieve synthetic records, edit an answer and check the gate. The UI includes an unsupported-answer example, threshold selection, JSON audit record and 14 regression fixtures.

## Scope and limits

- Three invented service records, not real SAAP products or customer data.
- Deterministic keyword retrieval, not embeddings or semantic/vector search.
- Lexical overlap is not entailment. Negation and plausible paraphrases expose false positives and false negatives. PASS is only a toy gate result, not a claim of truth or safety.
- No LLM, network calls, persistence, authentication or production integration.
- Next step: sentence-level cited-claim evaluation against a labeled dataset, with precision/recall and adversarial negation fixtures, before using this in a real product.

The sample is independent and is not affiliated with SAAP Technologies.

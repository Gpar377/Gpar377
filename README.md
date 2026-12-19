# Parthiv Gopa

CS (AI & ML) undergrad at SRM Institute of Science and Technology, Chennai, graduating 2028.

Most of what I build is about making AI output checkable: a pollution model scored at stations it never trained on, a spec extractor that has to quote its source sentence or abstain, agents that attack and patch a live Kubernetes cluster.

[Portfolio](https://www.gopaparthiv.in) · [LinkedIn](https://linkedin.com/in/parthiv-gopa-844319250) · [Email](mailto:gopaparthiv@gmail.com)

<!-- TODO: one "Now" line. Pick whichever is true, e.g.
**Now:** building production voice agents at AnserTech. Open to summer 2027 ML internships.
-->

## Publications

- **RuralFed: Lightweight Federated Learning for Privacy-Preserving Healthcare AI in Rural Hospitals.** IEEE ICVADV 2026. [Paper](https://ieeexplore.ieee.org/abstract/document/11470366/) · [Code](https://github.com/Gpar377/RuralFed)
- **Adversarial robustness and explainability for ML-based intrusion detection.** <!-- TODO: replace with the exact paper title --> P. Gopa, Grace Shalini. IEEE ICADS 2026. [Follow-up study](https://github.com/Gpar377/ids-systems)

## Open source

- **[qpiai/quantum-sdk](https://github.com/qpiai/quantum-sdk)**: implemented Canonical Quantum Amplitude Estimation using phase estimation ([#27](https://github.com/qpiai/quantum-sdk/pull/27)), fixed an unbound circuit-depth error ([#24](https://github.com/qpiai/quantum-sdk/pull/24)).
- **[CodeClarity](https://github.com/Sushma-1706/CodeClarity)**: added the code pattern recognition engine ([#38](https://github.com/Sushma-1706/CodeClarity/pull/38)).

## Selected work

| Project | What it does |
|:--|:--|
| [**NULLSTATION**](https://github.com/Gpar377/nullstation) | Estimates ground-level PM2.5 for Indian districts with no monitoring station, from satellite aerosol retrievals and ERA5 weather, and scores itself at stations held out of training. <!-- TODO: add the held-out error once train.py has run on real data --> |
| [**TraceSpec AI**](https://github.com/Gpar377/TraceSpec-AI) · [demo](https://tracespec-ai.vercel.app) | Fills industrial product specs from supplier datasheets. A value is kept only if the exact sentence it came from is found in a document linked to that product; otherwise it goes to a human. |
| [**Plumb**](https://github.com/Gpar377/plumb) | CI for brand content. Each draft is a pull request checked against brand policy and a facts ledger (exact numeric checks, then NLI, then an LLM judge for what's left) and ships with a signed audit receipt. CodeAxis Hackathon 2026. |
| [**IDS realizability study**](https://github.com/Gpar377/ids-systems) | Re-runs FGSM/PGD attacks on an intrusion detector while allowing only feature changes real traffic could produce. Hardened model reaches 89.6% on KDDTest+ and cuts evasion from 31% to 5%. |
| [**AIRA**](https://github.com/Gpar377/AIRA) | Red, blue and purple agents attack and patch a Kubernetes cluster, an LSTM predicts pod failures before they happen, and the battle logs become a QLoRA fine-tuning set for Gemma. |
| [**CrimeCopilot AI**](https://github.com/Gpar377/crimecopilot-ai) | Crime analysis console built for the Karnataka State Police Datathon 2026: Neo4j link analysis across suspects, vehicles and accounts, a LangGraph agent, and Kannada voice queries. |

<!-- TODO: put the result next to any hackathon you placed in, e.g. "Winner, ..." / "Finalist, ..." -->

**Built from scratch to learn how they work:** [container runtime](https://github.com/Gpar377/mini-container-runtime) · [CUDA matmul kernels](https://github.com/Gpar377/cuda-matmul-optimizer) · [LSM storage engine](https://github.com/Gpar377/lsm-storage-engine) · [Raft-replicated SQLite](https://github.com/Gpar377/distributed-sqlite-raft)

<!-- Keep a repo in the line above only if you can walk an interviewer through it for 10 minutes. -->

## Stack

- **ML:** PyTorch, scikit-learn, Hugging Face (QLoRA), LangGraph, SHAP
- **Backend:** Python (FastAPI), Node.js, Java (Spring Boot), PostgreSQL, Neo4j
- **Frontend:** TypeScript, React, Next.js, Tailwind CSS
- **Infra & systems:** Docker, Kubernetes, C++, Go, CUDA

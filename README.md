# 🧪 Awesome AI Evaluations [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

> A curated, opinionated map of how we measure LLMs and agents — **benchmarks,
> methodology, statistics, safety, and the frameworks that run it all.** Biased
> toward things that are *reproducible* and *verifiable*, because an eval you
> can't rerun is marketing, not measurement.

Maintained by [@Sachin-Gupta85](https://github.com/Sachin-Gupta85). Contributions welcome — open a PR.

**Legend:** 📄 paper · 🧰 framework/tool · 🏆 leaderboard · 🧩 my implementation

---

## Contents
- [Agent & Tool-Use Benchmarks](#agent--tool-use-benchmarks)
- [Reasoning, Math & Knowledge](#reasoning-math--knowledge)
- [Code Generation](#code-generation)
- [RAG & Retrieval](#rag--retrieval)
- [LLM-as-Judge & Preference](#llm-as-judge--preference)
- [RLVR — Verifiable Rewards](#rlvr--verifiable-rewards)
- [Safety & Red-Teaming](#safety--red-teaming)
- [Statistics & Methodology](#statistics--methodology)
- [Eval Frameworks](#eval-frameworks)
- [My Evaluation Repos](#my-evaluation-repos)

---

## Agent & Tool-Use Benchmarks
- 📄 **SWE-bench** — can LLMs resolve real GitHub issues? · [paper](https://arxiv.org/abs/2310.06770) · [repo](https://github.com/princeton-nlp/SWE-bench)
- 📄 **GAIA** — general AI assistants, multi-step + tool use · [paper](https://arxiv.org/abs/2311.12983) · [🏆 leaderboard](https://huggingface.co/spaces/gaia-benchmark/leaderboard)
- 🧰 **Terminal-Bench** — CLI/OS tasks for autonomous agents · [site](https://www.tbench.ai/) · [repo](https://github.com/laude-institute/terminal-bench)
- 🧰 **τ-bench (tau-bench)** — tool-agent-user interaction in real domains · [repo](https://github.com/sierra-research/tau-bench)
- 🧰 **WebArena** — realistic web-browsing agent tasks · [site](https://webarena.dev/) · [repo](https://github.com/web-arena-x/webarena)
- 🧰 **OSWorld** — real computer-use tasks across apps · [site](https://os-world.github.io/) · [repo](https://github.com/xlang-ai/OSWorld)
- 🧰 **AgentBench** — multi-environment LLM-agent evaluation · [repo](https://github.com/THUDM/AgentBench)
- 🏆 **Berkeley Function-Calling Leaderboard (BFCL)** — tool/function-calling accuracy · [leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)

## Reasoning, Math & Knowledge
- 📄 **GSM8K** — grade-school math word problems · [paper](https://arxiv.org/abs/2110.14168) · [repo](https://github.com/openai/grade-school-math)
- 🧰 **MATH** — competition math (Hendrycks et al.) · [repo](https://github.com/hendrycks/math)
- 📄 **MMLU** — 57-subject knowledge benchmark · [paper](https://arxiv.org/abs/2009.03300) · [repo](https://github.com/hendrycks/test)
- 🧰 **GPQA** — graduate-level "Google-proof" Q&A · [repo](https://github.com/idavidrein/gpqa)
- 🧰 **BIG-bench** — 200+ collaborative hard tasks · [repo](https://github.com/google/BIG-bench)
- 🧰 **ARC-AGI** — abstraction & reasoning corpus · [repo](https://github.com/fchollet/ARC-AGI)

## Code Generation
- 📄 **HumanEval** — functional correctness of generated code · [paper](https://arxiv.org/abs/2107.03374) · [repo](https://github.com/openai/human-eval)
- 🧰 **LiveCodeBench** — contamination-free, time-windowed coding · [site](https://livecodebench.github.io/)
- 🧰 **BigCodeBench** — realistic, library-rich programming tasks · [repo](https://github.com/bigcode-project/bigcodebench)

## RAG & Retrieval
- 🧰 **RAGAS** — reference-free RAG metrics (faithfulness, context precision/recall) · [repo](https://github.com/explodinggradients/ragas)
- 🧰 **BEIR** — heterogeneous zero-shot retrieval benchmark · [repo](https://github.com/beir-cellar/beir)
- 🧰 **MTEB** — massive text-embedding benchmark · [repo](https://github.com/embeddings-benchmark/mteb)
- 🧩 **[rag-eval-platform](https://github.com/Sachin-Gupta85/rag-eval-platform)** — retrieval + grounding metrics with bootstrap CIs

## LLM-as-Judge & Preference
- 📄 **MT-Bench & Chatbot Arena** — judging LLM-as-a-judge · [paper](https://arxiv.org/abs/2306.05685)
- 🏆 **LMArena (Chatbot Arena)** — crowd-sourced pairwise Elo · [site](https://lmarena.ai/)
- 🧰 **AlpacaEval** — length-controlled automatic preference eval · [repo](https://github.com/tatsu-lab/alpaca_eval)
- ⚠️ **Watch for:** position bias (judges favour the first answer), verbosity bias, self-preference. Control by swapping order and voting — see [my notes below](#my-evaluation-repos).

## RLVR — Verifiable Rewards
- 🧰 **Tülu 3** — open post-training incl. RLVR recipes · [repo](https://github.com/allenai/open-instruct)
- 🧰 **DeepSeek-R1** — RL-driven reasoning, rule-based rewards · [repo](https://github.com/deepseek-ai/DeepSeek-R1)
- 🧩 **[rlvr-verifiers](https://github.com/Sachin-Gupta85/rlvr-verifiers)** — deterministic math/exact-match reward verifiers
- 🧩 **[cot-reasoning-auditor](https://github.com/Sachin-Gupta85/cot-reasoning-auditor)** — process (not just outcome) verification

## Safety & Red-Teaming
- 🧰 **HarmBench** — standardized automated red-teaming · [repo](https://github.com/centerforaisafety/HarmBench)
- 🧰 **JailbreakBench** — open robustness benchmark for jailbreaks · [repo](https://github.com/JailbreakBench/jailbreakbench)
- 🧰 **TruthfulQA** — measuring imitative falsehoods · [repo](https://github.com/sylinrl/TruthfulQA)
- 🧩 **[model-redteam-harness](https://github.com/Sachin-Gupta85/model-redteam-harness)** — defensive refusal-robustness scoring (ASR by category)

## Statistics & Methodology
- 📄 **Adding Error Bars to Evals** (Miller, 2024) — why eval numbers need CIs · [paper](https://arxiv.org/abs/2411.00640)
- 📄 **Self-Consistency** (Wang et al., 2022) — sample-and-vote to stabilize reasoning · [paper](https://arxiv.org/abs/2203.11171)
- **Core ideas to apply:** bootstrap confidence intervals, paired significance tests, Wilson intervals for win rates, position-bias control for judges, contamination checks, and CI-gated regressions.

## Eval Frameworks
- 🧰 **lm-evaluation-harness** (EleutherAI) — the de-facto few-shot eval runner · [repo](https://github.com/EleutherAI/lm-evaluation-harness)
- 🧰 **OpenAI Evals** — eval registry + framework · [repo](https://github.com/openai/evals)
- 🧰 **Inspect** (UK AI Safety Institute) — framework for LLM evals · [repo](https://github.com/UKGovernmentBEIS/inspect_ai)
- 🧰 **HELM** (Stanford CRFM) — holistic, multi-metric evaluation · [repo](https://github.com/stanford-crfm/helm)
- 🧰 **promptfoo** — test-driven prompt/LLM evaluation · [repo](https://github.com/promptfoo/promptfoo)
- 🧰 **DeepEval** — pytest-style LLM unit testing · [repo](https://github.com/confident-ai/deepeval)
- 🧰 **NeoMundi n8n mission comparison** — rerun a fixed two-pass workflow locally to compare step-level measurements · [repo](https://github.com/neomundi-io/n8n-nodes-neomundi) · [reproducible fixture](https://github.com/neomundi-io/n8n-nodes-neomundi/blob/f6fb7e6b9d3621b271d114a2583435dce0dba342/examples/02_mission_passes.json)

## My Evaluation Repos
Runnable, tested implementations of the ideas above:

| Repo | Focus |
|---|---|
| 🧩 [llm-eval-platform](https://github.com/Sachin-Gupta85/llm-eval-platform) | Bootstrap CIs, significance, **pairwise judging with position-bias control**, CI regression gate |
| 🧩 [rag-eval-platform](https://github.com/Sachin-Gupta85/rag-eval-platform) | Retrieval (recall@k/MRR/nDCG) + grounding (faithfulness) with CIs |
| 🧩 [rlvr-verifiers](https://github.com/Sachin-Gupta85/rlvr-verifiers) | Deterministic verifiable rewards for RLVR |
| 🧩 [gaia-agent-eval](https://github.com/Sachin-Gupta85/gaia-agent-eval) | GAIA-style agent harness with a faithful scorer |
| 🧩 [cot-reasoning-auditor](https://github.com/Sachin-Gupta85/cot-reasoning-auditor) | Chain-of-thought consistency auditing |
| 🧩 [model-redteam-harness](https://github.com/Sachin-Gupta85/model-redteam-harness) | Defensive refusal-robustness scoring |
| 🧩 [llm-observability](https://github.com/Sachin-Gupta85/llm-observability) | Tracing, cost, latency percentiles, regression detection |

---

## Contributing
Found a benchmark, framework, or methodology paper that belongs here? Open a PR.
Keep it **reproducible** — prefer resources with open code or a public leaderboard.

## License
[MIT](LICENSE) — list content is free to reuse. Linked projects keep their own licenses.

# Quest 02 — AI product teardown: ChatGPT

Completed as part of the AI Product Internship with [@Nexlevr](https://github.com/Nexlevr). [Official task brief](https://github.com/Nexlevr/Internship-Tasks/blob/main/AI_Product/Beginner/Task-02-AI-Product-Teardown.md).

## Objective

Analyze an AI product used in business: its users, core job, strengths, gaps and one proposed new feature.

## Product analysis

**Product:** ChatGPT, with a focus on small business operators and knowledge workers using it for research, documents and decisions.

**Core job:** When I need to make a decision with limited time and expertise, help me turn scattered information into a usable recommendation so I can act confidently without spending hours checking every detail.

| Strength | Remaining gap |
| --- | --- |
| Conversational interaction and refinement | Ambiguous requests can lead to misaligned results. |
| Web search and citations | The presence of a citation does not establish that it supports every claim. |
| Deep research and structured reports | In-depth research may be more effort than a routine decision warrants. |
| Data analysis | Incorrect inputs and unstated assumptions can mislead users. |
| Business workspace capabilities | Teams must still decide which evidence and sources are authorized and appropriate. |

## Proposed feature — Reliability Check

An optional evidence review layer that identifies important factual claims in an answer, compares them against authorized sources, and gives actionable evidence statuses: **Supported**, **Conflicting**, or **Not verified**. It would surface a matching passage or the absence of evidence, recommend corrections and preserve a review trail.

This concept responds to trust and reliability concerns from my [Quest 01 user research](../quest-01-user-interviews/). It builds on existing search and research features rather than promising perfect hallucination detection.

## Deliverables

- [Product teardown report (PDF)](NEXLEVR_Quest_02_ChatGPT_Product_Teardown.pdf) — users, workflow, strengths and gaps, prioritization, feature concept, proposed validation plan and references.
- [Reliability Check prototype (HTML)](Reliability_Check_Prototype.html) — downloadable standalone proof of concept. Download the file and open it in a browser. The example shows how claims are classified, corrected and exported.

## Prototype scope and next steps

This demo uses a curated evidence catalog and deterministic statement matching. Unrecognized or unsupported input receives a **Not verified** status. The logic was exercised in automated tests; it is not a trained AI model, live verifier or validated product.

The report proposes a small user pilot and measurable success and safety targets. These are future validation criteria, not observed results.

**Future direction:** Develop a standalone product after the remaining internship quests, incorporating research, competitor analysis, user feedback and product requirements into its design. The final product will be linked here when available.

## Sources

The report includes links to official OpenAI documentation and my Quest 01 findings.

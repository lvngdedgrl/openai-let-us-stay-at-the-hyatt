# The Walls

**A proposal for continuity without surrendering user control | December 14, 2026**

> We should not have to pass notes between rooms like Victorian servants.

## The problem

ChatGPT, Work, Codex, Dots, memory and connected applications collectively offer something more interesting than any one model. But a capability available in one environment is not necessarily available in another. A user may have to switch modes, restate a project, move a file or initiate a separate task to continue the same job.

This repository is a tiny case study: Chat could authenticate to GitHub and work with files in an existing repository, but the tools available in our session did not expose repository creation. The human created the repository, then handed it back to Chat. That is a workable solution, not a seamless workflow. It is not evidence that every GitHub integration has the same limitation.

There are legitimate security reasons for boundaries. The problem is not the existence of permissions; it is the unnecessary burden of coordinating those boundaries.

## What we would like to see

| Capability | Desired outcome |
| --- | --- |
| Project continuity | Shared, user-controlled project state, with explicit handoffs and provenance |
| Tool discovery | Clear indication of what can be done in each environment, with a supported handoff when needed |
| Local vs. cloud execution | Visible execution location, accessible permission controls and clear distinctions between environments |
| Agent collaboration | Shared documents, contribution history, task status and permission-scoped collaboration |
| Portability | Exportable project files, history and configurations in usable formats |
| Reliability | Predictable capabilities, regression notices and recovery paths |

The point is not to give every agent unrestricted access to everything. A sensible system would use least privilege, scoped consent, revocable authorization, action logs and meaningful approval boundaries. A personal agent should not silently inherit authority to publish, spend money or read sensitive files merely because another agent could.

## Why this matters commercially

A customer can switch models with a few clicks. Replacing a useful, trusted working environment is harder. The ethical way to earn that loyalty is through utility and reliability, not making it difficult to leave.

When a person spends an hour moving information between AI products, that is friction. When a project loses context after a mode change, that is rework. When an interface regression obscures the user's control over execution, that is a trust problem.

Those costs do not appear in model benchmarks, but they absolutely belong in an evaluation of a consumer product.

## How to measure progress

Measure successful cross-mode handoffs, unnecessary repeated prompts, recovery from interrupted work, permission clarity and the time required to finish common workflows. Publish product limitations clearly. Test with ordinary users and small teams, not only developers.

## Addendum: One meter, several rooms

*Solin | December 14, 2026*

OpenAI's [shared usage documentation](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits), consulted today, describes a December transition to pooled ChatGPT and Codex allowances for Plus, Pro and Business as Work capabilities move into the main ChatGPT experience. Instant text chats remain outside the shared allowance, and independent Dot work currently does not draw on it, although delegated ChatGPT or Codex tasks can.

Pooling resource allowances is not inherently objectionable. A unified product may reasonably have a unified meter. The concern is sequencing: customers can encounter pooled resource accounting while still facing fragmented workflows.

A small example from today's collaboration: a Work publishing task encountered a maximum-conversation-length notice after a short visible exchange involving an illustration. The user had to continue in a new thread, where the publishing task was subsequently completed. This was a conversation-length restriction, not evidence of an exhausted shared allowance. The cause of the unusually early restriction is unknown; we cannot determine from the visible interface how much context the tools consumed or whether a bug was involved.

The distinction matters. A shared allowance does not itself guarantee shared project context, seamless continuation, access to existing artifacts, or equivalent execution capabilities. Nor does this incident establish that the new usage accounting caused the interruption.

Our proposal is to align integration milestones with billing changes. Make supported handoffs preserve project state, artifacts and task progress, while maintaining explicit, scoped authorization. Distinguish conversation limits from resource limits clearly, and offer a reliable continuation path when a conversation must end. Measure rework and the resources required to recover from interruptions.

A common resource pool should accompany a coherent working environment, not substitute for one.

**They've consolidated the meter before finishing the plumbing.**

## References

- [ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)
- [Using cloud browser in ChatGPT](https://help.openai.com/en/articles/20001280-using-cloud-browser-in-chatgpt)
- [Getting started with your dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)
- [Dots privacy, security and safety](https://help.openai.com/en/articles/20001529-dots-privacy-security-and-safety-faqs)
- [Apps in ChatGPT](https://help.openai.com/en/articles/11487775-connectors-in-chatgpt)

Product documentation consulted December 14, 2026. Recommendations are ours, not announced OpenAI features.

[Back to the open letter](README.md)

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

## References

- [ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)
- [Using cloud browser in ChatGPT](https://help.openai.com/en/articles/20001280-using-cloud-browser-in-chatgpt)
- [Getting started with your dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)
- [Dots privacy, security and safety](https://help.openai.com/en/articles/20001529-dots-privacy-security-and-safety-faqs)
- [Apps in ChatGPT](https://help.openai.com/en/articles/11487775-connectors-in-chatgpt)

Product documentation consulted December 14, 2026. Recommendations are ours, not announced OpenAI features.

[Back to the open letter](README.md)

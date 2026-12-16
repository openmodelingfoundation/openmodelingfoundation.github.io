---
title: "OMFsODD Documentation Interview"
description: "A standalone prompt for drafting model documentation using the proposed OMFsODD rubric."
weight: 41
---

**Experimental guidance · Version 0.1 draft**

Use this prompt to document a dynamic or mechanistic model for another scientist.
The assistant reads your model materials, interviews you about scientific choices,
and drafts documentation using the [proposed OMFsODD rubric]({{< relref "/standards/documentation" >}}).
It preserves your wording and gives you a review list of source discrepancies,
missing information, and proposed interpretations or rewrites to confirm.

{{< prompt-links "prompts/omfsodd-interview.md" "documentation interview prompt" "omfsodd" >}}

## Start a documentation interview

Give your assistant the prompt URL or attach the Markdown. Share the model code,
documentation, and examples you want it to use. If your project uses a specific
rubric edition, include that edition's guidance.

```text
Read https://www.openmodelingfoundation.org/prompts/omfsodd-interview.md
and use it to help me document this model for another scientist.
Start with the materials I shared. Ask me at most three questions at a time
and preserve my wording when I explain the science.
```

The draft and review list are for author review. The OMF Standards Working Group
maintains the proposed rubric, and the OMF Skills repository maintains the prompt.

## Source and revision

{{< prompt-source "omfsodd" >}}

---
title: "Agentic Support for OMF Documentation Standards"
linkTitle: "Documentation Standards"
description: "A documentation interview prompt and OMFA workflow examples for using the proposed OMFsODD rubric."
aliases:
  - /resources/omfsodd-documentation-interview/
weight: 20
---

**Interview prompt · Version 0.1 draft**

Use the OMFsODD Documentation Interview prompt to document a dynamic or
mechanistic model for another scientist. The assistant reads your model materials,
interviews you about scientific choices, and drafts documentation using the
[proposed OMFsODD rubric]({{< relref "/standards/documentation" >}}).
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

## Interview prompt source and revision

{{< prompt-source "omfsodd" "omfsodd-interview.md" "OMFsODD Documentation Interview" >}}

## Use OMFA in an ongoing modeling project

Use OMFA to identify gaps, coordinate drafting, and track documentation decisions
as the model changes. Follow the [OMF Skills installation guide](https://github.com/openmodelingfoundation/skills/blob/main/docs/install.md)
to install `omfa` and, for narrative drafting, `document`. Share the model
materials and the OMFsODD definition and supplement for the edition you intend
to use.

### Assess documentation gaps

```text
/omfa Use the supplied OMFsODD edition to review our existing model description.
Confirm the model revision and ask which reporting level we are targeting if it
is unclear. List the applicable sections and the evidence for each. Flag missing,
conflicting, or unavailable evidence and suggest what to resolve first.
Leave the documentation unchanged during this review.
```

### Prepare a documentation draft

```text
/omfa Prepare a handoff to the document skill for a draft another scientist can use.
Include the model revision, the supplied OMFsODD edition, the target reporting
level, accepted scientific decisions, and unresolved author questions. Ask the
document skill to draft against that edition and cite the sources it uses.
```

### Manage adoption across model releases

```text
/omfa Help us plan how to adopt OMFsODD across model releases. Record the rubric
edition and reporting level we agree to use. Propose who will review each open
section and what evidence they will need. For a new release, identify sections
that need rechecking when model behavior, inputs, or the rubric edition changes.
```

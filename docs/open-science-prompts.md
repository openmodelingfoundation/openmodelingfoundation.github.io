# Publishing standalone Skills prompts

Skills owns the standalone prompts in `prompts/open-science/` and
`prompts/omfsodd/`, along with the open science audit report template and
behavioral evaluations. This website owns explanations, starter prompts,
presentation and the dependency pins. The prompts have separate resource
pages and can be updated independently.

## Published sources

`data/open-science-source.json` pins the full Skills commit and four SHA-256
checksums. It selects the commit associated with
[v2026.11.1](https://github.com/openmodelingfoundation/skills/releases/tag/v2026.11.1).
`data/omfsodd-source.json` pins the OMFsODD interview commit and checksum
independently. A Skills release is optional. The build fetches the full commit
SHA from the pin. When present, the release label links to the corresponding
GitHub release.

The `prompt-resources.html` partial reads each pin through Hugo data,
retrieves each source, verifies its checksum and publishes the original bytes
through `resources.Copy`. A cached partial shares the resources between the
page's shortcodes within a build. Retrieval is fresh each build. Missing files,
HTTP errors or checksum mismatches fail the build. A 128 KiB content-size check
runs after retrieval; Hugo buffers responses, so it is not a streaming limit.

The site serves these Markdown downloads.

- `/prompts/open-science-agent.md`
- `/prompts/open-science-audit-report.md`
- `/prompts/open-science-tutor.md`
- `/prompts/open-science-sandbox.md`
- `/prompts/omfsodd-interview.md`

Each resource page links to its source revision and checksum record at
`/prompts/open-science-source.json` or `/prompts/omfsodd-source.json`. Resource
permalinks support URL prefixes.

## Local drafts

```sh
make serve PROMPTS_SOURCE=/absolute/path/to/skills
make render-site-isolated PROMPTS_SOURCE=/absolute/path/to/skills
make site-check PROMPTS_SOURCE=/absolute/path/to/skills
```

The optional Compose overlay mounts the checkout's `prompts/` read-only as
`assets/prompts-local/` and sets `HUGO_PROMPTS_LOCAL=1`.
Hugo publishes those assets, computes their actual hashes and labels the source
record `local-preview` without release or commit claims. Drafts may differ
from the release; missing files still fail. Never use this mode for deployment.

Hugo watches the mounted assets. Restart the preview when changing the checkout
path. Local prompts do not require GitHub retrieval; the full site still needs
its other dependencies, including Hugo modules and bibliography tooling.

## Update and verify

1. Review and publish the source changes in Skills with the required
   authorization. Confirm the exact commit is retrievable from the OMF Skills
   repository. If the PR was squash-merged, use the resulting commit SHA.
2. Update `revision` and the affected hashes from exact committed bytes. Set
   `release` if the commit corresponds to a Skills release. Update any prompt
   version shown on the resource page.
3. Without `PROMPTS_SOURCE`, run `make content-test`,
   `make render-site-isolated`, `make site-check` and `make html-check`.
   Each render checks published hashes, revision links and bibliography output.
   `site-check` includes `/preview/` deployment. Tests exercise actual Hugo
   partials, including missing sources, warm-cache failures and local drafts.
4. Review the diff before an authorized commit, push or deployment. Older output
   left by a failed build is not a successful deployment artifact.

These are website checks, not behavioral prompt evaluations. See [generated content](generated-content.md)
for bibliography and Awesome policies.

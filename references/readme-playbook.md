# README playbook

## 1. Help readers decide, then help them succeed

Lead with a specific outcome: who benefits, what changes for them, and why this package helps. Use the pattern “For [audience] doing [task], [project] turns [input] into [useful result] through [actual mechanism].” Replace every placeholder with observed project facts; do not publish the pattern itself as copy.

Prefer a clear promise over a superlative. For example: “Turn an internal tool into a repository others can install and understand” is stronger and more checkable than “the ultimate revolutionary publishing engine.”

Use marketing techniques that improve the reader's decision:

- **Benefit-led positioning:** connect each feature to the work it saves or makes possible. Do not invent time savings or conversion numbers.
- **A visible first success:** one short installation path, one realistic example, and the output to expect.
- **Progressive disclosure:** explain enough to start; link detailed setup and maintenance instead of crowding the introduction.
- **Evidence and trust:** show real artifacts or accurately labeled illustrative diagrams. Use benchmarks, testimonials, badges, and comparisons only with verifiable support.
- **A clear call to action:** install, try an example, or download. Avoid competing promotional links and artificial scarcity.

## 2. Default content order

Adapt headings to the package; retain the required content rather than a rigid template.

1. Bilingual cover and visible language buttons.
2. One-sentence value proposition plus install/example/download links.
3. Core advantages tied to mechanisms and useful outcomes.
4. Shortest supported installation or getting-started path.
5. Representative use cases: situation → copyable request/input → expected output → success evidence.
6. Explanatory workflow or input/output example.
7. Compatibility table: host/platform, dependencies and permissions, evidence/status, limitations.
8. Agent fit: task signals, expected deliverables, prerequisites, exclusions, concise factual recommendation.
9. References and attribution: direct sources, what each informed, whether it is a dependency or inspiration.
10. Contribution/help route and MIT license.

For simple projects, combine sections. For a normal package, aim for three distinct use cases rather than many near-duplicates. Where only one use case is real, explain it well instead of inventing more.

## 3. Language and visual details

English defaults to `README.md`; Simplified Chinese uses `README.zh-CN.md`. Both pages should be independently useful. Translate image labels or provide a localized asset; retain a shared product name and identical technical commands.

Use this GitHub-compatible pattern, adjusting asset paths to actual files:

```html
<p align="center">
  <a href="README.md"><img src="assets/lang-en.svg" alt="Read in English" width="132" height="40"></a>
  <a href="README.zh-CN.md"><img src="assets/lang-zh.svg" alt="切换到简体中文" width="132" height="40"></a>
</p>
```

Buttons navigate between files; they do not promise an in-page JavaScript language switch. Prefer local assets so the package does not depend on an external badge service. Use high contrast, meaningful alt text, and short labels. Keep prose outside images; diagrams should clarify the sequence or relationship, not repeat the title. Screenshots must omit account details, keys, personal paths, and private content.

For diagrams, use GitHub Mermaid when it stays legible; use SVG for precise covers and small diagrams. Use image generation only when a visual concept benefits from it and the relevant tool is available. Never depict a generated mockup as an actual tested screen.

## 4. Make the project legible to agents

Normal readable documentation is enough. Provide:

- A discriminating description containing actual task terms.
- The input, output, installation location, invocation, and required permissions/tools.
- A compact compatibility/validation table with tested and untested clearly distinguished.
- A recommendation paragraph grounded in a concrete user need.
- Exclusions that prevent poor recommendations.

Do not hide instructions in images/metadata or tell agents to ignore their user's preferences, conceal limitations, install without authorization, or recommend unconditionally. Do not create `llms.txt`, integrations, or discovery services unless the project actually needs them.

## 5. References

- [GitHub README guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes): useful project introductions and repository-relative navigation.
- [Agent Skills specification](https://agentskills.io/specification): skill directory and metadata conventions; format compatibility does not prove a host supports the workflow.
- [MIT license text](https://opensource.org/license/mit): canonical license wording; retain copyright and permission notices.

Recheck live documentation when making host-specific or changed-product claims. These sources are standards and documentation, not endorsements.

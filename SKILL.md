---
name: github-packager
description: Package a project, skill, script, template, or guide for GitHub with bilingual English/Chinese READMEs, language buttons, explanatory visuals, compelling evidence-backed positioning, use cases, compatibility, references, and MIT licensing. Use for GitHub 打包、开源包装、发布准备、README 展示升级; publish only when the user authorizes publication.
license: MIT
---

# GitHub 打包 / GitHub Packager

Turn useful work into a public package that people can understand, try, and share, and that agents can accurately assess and recommend. Respond in the user's language. The skill packages existing content; it does not silently invent missing product features.

## 1. Establish the package and publishing scope

- Inspect the supplied content, applicable project instructions, current Git state, remotes, README, license, and existing releases. Confirm the authenticated GitHub owner and whether the repository already exists. Reuse the intended repository instead of creating a duplicate.
- Distinguish local packaging, updating an existing public repository, and publishing a new public repository. “Draft only”, “先讨论”, and “不要发布” stop at local preparation. Explicit “publish/share to my GitHub” authorizes the named package's routine commit, push, and release steps without a redundant final confirmation. Automatic skill discovery alone grants no publishing permission.
- Resolve low-impact choices directly: a short English kebab-case repository name, English default README, Simplified Chinese alternate, and existing project layout. Ask only for missing information that changes destination, rights, content scope, or authorization. Finish independent preparation first.
- For an existing private repository, prefer a clean public export of the approved files. Do not expose its entire history or change repository visibility without explicit authorization covering that exposure. Never force-push, delete releases, or overwrite unrelated local work as a packaging shortcut.

## 2. Establish what can honestly be promised

Inspect the actual entry points, capabilities, examples, dependencies, and validation evidence. Separate implemented behavior from planned features and unverified portability. Choose a specific audience, the problem it solves, a concrete outcome, and the shortest supported route to a first useful result.

Before authoring the README, read [references/readme-playbook.md](references/readme-playbook.md). Its writing and visual criteria apply to every package, including this skill's own repository.

Use these six requirements as the acceptance contract:

| Requirement | Required output and check |
|---|---|
| Bilingual with buttons | `README.md` and `README.zh-CN.md`, equivalent capability and permission claims, visible English / 简体中文 image-link buttons on both pages; test navigation both ways. |
| Illustrated | A legible cover plus an explanatory workflow, real screenshot, annotated example, or input/output visual. Essential information also exists as text; inspect actual rendering. |
| Compelling for humans and agents | Clear value, concrete advantages, low-friction start, an honest recommendation summary, search-friendly terms, and a bounded “when to use / when not to use” section. |
| Explicit use cases | Representative scenarios with a user request/input, expected output, and what counts as success. Label hypothetical examples; never dress a mockup as a working product. |
| Compatibility, advantages, references | State requirements, supported versus untested hosts, relevant tradeoffs, limitations, and direct source/attribution links with the role of each source. |
| MIT | Root `LICENSE` with the full MIT text, actual copyright holder/year, and matching README/frontmatter metadata where supported. |

## 3. Build the smallest complete public package

- Preserve the real usable artifact and its install/run path. Prefer existing README, assets, and documentation over parallel copies. Keep process evidence in an existing support area; do not create unused folders or a separate website by default.
- Use ordinary GitHub Markdown and relative repository links. Language buttons are accessible links styled with small SVG images, not JavaScript controls. Reuse the bundled `assets/lang-en.svg` and `assets/lang-zh.svg`; adapt paths if the package uses another layout. For an explicitly requested standalone website, a real in-page toggle is a separate deliverable.
- Use original diagrams or permission-cleared images. For apps, prefer a verified screenshot of the relevant flow; for skills and guides, explain the transformation or process. Never add a decorative image as the only explanation.
- Translate meaning, examples, caveats, and installation behavior together. Code identifiers and commands stay exact. Do not claim bilingual runtime support merely because both READMEs exist.
- Make the quick start copyable and test it in isolation where possible. For a skill, identify its directory in the repository and the required host capabilities. Do not hardcode a private machine path or assume every host uses the same skill directory.
- New distributable work should use MIT. Preserve third-party license notices and attribution. A request for MIT does not permit relicensing somebody else's incompatible material: isolate the conflict, continue unaffected packaging, and resolve rights or remove/replace that material with authorization before publishing it. State the coverage explicitly: the root MIT grant covers only material the publisher can license; third-party files retain their own terms, with exceptions identified in the README. Do not assign the publisher as author of third-party work.
- Stage an explicit file list. Review the exact diff and proposed public tree for credentials, private paths, conversation logs, hidden configuration, personal data, large generated files, and copied material lacking rights. Check reachable history if pushing an existing repository; `.gitignore` does not remove committed secrets. Use sanitized examples.

## 4. Validate before and after publishing

Before external changes:

1. Check that both languages cover the six requirements and describe the same real capabilities. Validate frontmatter/UI metadata when packaging a skill; run any bundled checker if present. Structural validation does not establish runtime behavior.
2. Resolve local document/image links, parse SVG assets, and inspect covers, diagrams, tables, and button readability. Check narrow-screen presentation and text alternatives. Do not call an unrendered visual reviewed.
3. Exercise the documented install or usage path in an isolated destination without replacing the user's installation. For material without an executable path, inspect that the distributed files contain the promised usable content.
4. Review publication scope, license coverage, public file list, and existing history. State any remaining validation limits accurately.

When publication is authorized:

- Use an available authenticated GitHub connector or `gh`/Git. Follow branch protections and project policy. Reuse existing credentials through their tools; never print tokens. If a mutation has an uncertain result, inspect remote state before retrying. Stop blind retries when the same failure recurs without new evidence; report the blocker and preserve the prepared package.
- Create or update the intended repository with a concise description and a few accurate topics. Do not automatically post to other social platforms, contact people, or create promotional issues elsewhere.
- For a first distributable release, choose a new unused version tag, build a ZIP from the exact committed/tagged public files, inspect its contents, include a SHA-256 checksum, and publish release notes describing the actual capabilities and validation scope. Do not overwrite an existing tag or asset. A documentation-only update need not create a runtime release; say whether the old archive remains unchanged.
- Confirm the remote commit and public visibility. Inspect the actual GitHub README in both languages, click both language buttons, and verify important install/download links. Download the release archive and checksum, compare the digest, inspect/extract safely in isolation, and check it matches the tagged source. Repeat the documented install/use check from the downloaded ZIP, including the top-level folder and required resources. A local push or a release API response alone is insufficient evidence of a usable public download.
- If a capability is unavailable, complete unaffected work and identify the specific unverified requirement. Never report draft files, private repositories, simulated tests, or pending uploads as a completed public release.

## 5. Handoff

Give the public repository, language-specific README and download links, version, what was verified, and any material limitation. For an installed skill, give its English invocation name; confirm installation only after checking the installed files. Update the project's existing state and validation record with date, immutable commit/tag identifiers, and actual evidence. Do not create a Goal, recurring automation, or unrelated task merely to package content.

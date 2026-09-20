# Validation record

## v0.1.0 preparation: 2026-09-20

- The bundled skill validator returned `Skill is valid!` for the new runtime instruction file.
- An independent agent performed a read-only review of four simulated requests: private project with internal history, local-only README draft, conflicting third-party licensing, and explicitly authorized publication of an original skill. No remote mutation or installation occurred in that review.
- All six requested packaging dimensions were covered. The review led to two changes: explicitly scope MIT around third-party exceptions, and repeat installation checks using the final downloaded ZIP.
- The public instructions use English and both READMEs explain the same workflow, publication scope, and validation limits. Examples are labeled illustrative.

This record distinguishes static checks and simulated decisions from actual publication and installation. Other agent hosts and Windows/Linux end-to-end execution are not tested. No claim of increased installs, conversion, or recommendation rates has been measured.

- Local checks passed for all relative documentation/asset links outside code examples, balanced code fences, metadata limits and invocation, and SVG XML.
- Reviewed the public file set for private filesystem paths, credentials, and conversation content; no such material was found. The package has a new history rather than a copy of an internal repository.
- Visually inspected both original covers and the reusable language buttons in a browser.
- Installed a new local `github-packager` skill directory without replacing an existing skill. Compared every installed file with the prepared source and reran the structural validator successfully. Discovery in a new conversation is not yet tested.

- An unsigned browser could read the public repository and both README languages. Both language buttons navigated correctly. Cover and button readability was checked at desktop width and a 560-pixel viewport. The workflow rendered; its initial horizontal layout was changed to vertical after the narrow-screen check exposed small labels.
- GitHub reported public visibility and recognized MIT. The skill-installer downloaded commit `210bfe4fc6fc8050bc0faa9fd559034a2c1a9fc5` into an isolated destination; all 14 tracked files matched the source.

## Public release: 2026-09-20

- Release: [v0.1.0](https://github.com/thejaytang/github-packager/releases/tag/v0.1.0), GitHub release ID `392392860`, published at `2026-09-20T10:21:18Z`.
- Tagged source commit: `324fa53441d816a05b49a7546a07bedc6e4d4464`. The initial horizontal diagram was replaced by a vertical diagram and both languages were visually rechecked at a 560-pixel viewport.
- Followed the README download link in an unsigned browser to the public release. Downloaded both uploaded assets and verified the ZIP against its SHA-256 checksum.
- ZIP SHA-256: `0012879e785ee5f74ce55c71a6b3e6798549c308eed041a107f5f3a0806afaef`.
- Inspected the archive's safe top-level `github-packager/` layout and compared all 14 files with the tag. Extracted and installed the downloaded package in an isolated skill destination; all files matched and the skill validator returned `Skill is valid!`.
- The main branch adds this post-release evidence and updated state. The v0.1.0 archive remains an immutable snapshot of the tagged source; runtime instructions are unchanged by the evidence update.

This self-packaging run verifies repository presentation and delivery. It does not prove automatic skill selection in a fresh conversation, general success across other projects, or increased adoption.

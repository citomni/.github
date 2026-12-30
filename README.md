# CitOmni

**Low overhead. High performance. Ready for anything.**

CitOmni is a modular PHP framework for HTTP and CLI applications. Its current core packages target **PHP 8.5+** and are delivered as Composer dependencies rather than copied into application source trees.

This repository holds the organization's governance and the package catalog. What CitOmni is, how to get started and how it works are documented in citomni/docs: start with [What CitOmni is](https://github.com/citomni/docs/blob/main/README.md#what-citomni-is) or [Get started](https://github.com/citomni/docs/blob/main/get-started.md).

[Website](https://www.citomni.com) | [GitHub organization](https://github.com/citomni) | [All public repositories](https://github.com/orgs/citomni/repositories) | [Documentation](https://github.com/citomni/docs)

---

## CitOmni ecosystem

CitOmni is an ecosystem of libraries, providers, project skeletons, and supporting repositories. The tables below describe the **publicly visible GitHub repositories**, not a guarantee that every repository is a published, production-ready Composer package or that every access-controlled CitOmni package is publicly visible.

### Core, runtimes, and reusable capabilities

| Area | Repository | Responsibility |
|---|---|---|
| Application core | [`citomni/kernel`](https://github.com/citomni/kernel) | Shared `App`, read-only `Cfg`, deterministic composition, base classes, and compiled-map mechanics. |
| HTTP delivery | [`citomni/http`](https://github.com/citomni/http) | HTTP kernel, routing, request/response, templates, sessions, cookies, CSRF, and HTTP-specific utilities. |
| CLI delivery | [`citomni/cli`](https://github.com/citomni/cli) | CLI kernel, command dispatch, diagnostics, terminal output, and cache-management commands. |
| Shared infrastructure | [`citomni/infrastructure`](https://github.com/citomni/infrastructure) | MySQL/MariaDB access, value conversion, JSONL logs, secrets, translations, outbound HTTP, email, and brute-force protection. |
| Image processing | [`citomni/image`](https://github.com/citomni/image) | Image inspection, deterministic transformations, encoding, output verification, and captcha-image rendering. |
| File intake and storage | [`citomni/upload`](https://github.com/citomni/upload) | Validated file intake, public/private local storage, and image outputs delegated to `citomni/image`. |
| Document viewing | [`citomni/pdf-viewer`](https://github.com/citomni/pdf-viewer) | Sandboxed in-browser viewer for PDF, JPEG, and PNG documents, with positioned text extraction and OCR. PDF.js and Tesseract.js ship with the package and are served by the application itself. |
| Long-running jobs | [`citomni/jobrunner`](https://github.com/citomni/jobrunner) | DB-backed jobs executed through fresh CLI processes, with job state, logs, progress, heartbeat, and cancellation. |
| Conversational AI | [`citomni/helloai`](https://github.com/citomni/helloai) | Normalized chat requests/responses, provider adapters, profiles, and optional DB-backed caching. |
| MCP server | [`citomni/mcp`](https://github.com/citomni/mcp) | MCP endpoint for AI clients over authenticated Streamable HTTP, with fixed bearer tokens or optional single-owner OAuth, exposing only the tools the application registers in cfg. |
| Danish public data | [`citomni/danish-public-sector-data`](https://github.com/citomni/danish-public-sector-data) | Reusable clients for selected Danish public-sector registries and data sources. |
| Scaffold lifecycle | [`citomni/installer`](https://github.com/citomni/installer) | Discovers and materializes package-owned application files, with environment selection, repair, and synchronization. |
| Test tools | [`citomni/testing`](https://github.com/citomni/testing) | Suite runner, test app, test database, test server, browser driver, and temporary directories for the test suites of packages and applications. For development only, in `require-dev`. |

### Project starting points and reference packages

| Repository | Responsibility |
|---|---|
| [`citomni/app-skeleton`](https://github.com/citomni/app-skeleton) | Current mode-neutral project skeleton for new HTTP, CLI, or combined applications. |
| [`citomni/provider-skeleton`](https://github.com/citomni/provider-skeleton) | Mode-neutral starting point for new CitOmni provider packages. |
| [`citomni/demo-app`](https://github.com/citomni/demo-app) | Runnable reference application and guide tree: a README per folder with the rules for that kind of file in application code. It installs `citomni/demo-provider` to show the host app's side. |
| [`citomni/demo-provider`](https://github.com/citomni/demo-provider) | Reference provider package and guide tree: a README per folder with the rules for that kind of file, and a site notices feature that shows each layer the canonical way. |

### Documentation, governance, and repositories in preparation

| Repository | Responsibility or status |
|---|---|
| [`citomni/docs`](https://github.com/citomni/docs) | What CitOmni is, getting started, cross-package concepts, contracts and technical standards, and technical reports. |
| [`citomni/.github`](https://github.com/citomni/.github) | Organization profile, shared GitHub templates, contribution policies, and security reporting. |
| [`citomni/pdf`](https://github.com/citomni/pdf) | PDF provider package in preparation, without a release. It checks that an upload is shaped like a PDF and has a capability report for deploys, but no PDF operation ships yet: Reading, generating, and assembling PDF files is **planned**. [Status](https://github.com/citomni/pdf#status) in its README lists each part. |

### Archived repositories

These repositories are read-only on GitHub and receive no updates, including security fixes.

| Repository | Responsibility or status |
|---|---|
| [`citomni/vectorembedding`](https://github.com/citomni/vectorembedding) | Normalized embedding requests/responses and provider-specific adapters. Its development is paused. |
| [`citomni/knowledgebase`](https://github.com/citomni/knowledgebase) | Document ingest, chunking, hybrid retrieval, search, and knowledge-grounded question answering. It is unfinished, and its development is paused. |
| [`citomni/http-skeleton`](https://github.com/citomni/http-skeleton) | Older HTTP-specific application skeleton. Its documented PHP 8.2-era setup does **not** represent the current recommended starting point. |

Additional access-restricted or application-specific projects can exist outside this public index. For example, internal CitOmni work may involve `citomni/authenticate`, `citomni/admin`, or `citomni/devkit`. Their current distribution, access requirements, and licenses must be verified individually; their names here are **not** a promise of publicly accessible Composer packages.

For a live inventory, use [the organization's repository list](https://github.com/orgs/citomni/repositories). For any particular dependency, its **current source, `composer.json`, README, and license** take precedence over this overview.

---

## Security, privacy, and responsible disclosure

CitOmni aims for explicit security boundaries and predictable handling of sensitive operations. Its HTTP package provides primitives such as CSRF, cookies, sessions, webhook verification, and request/response handling; identity and authorization policies remain the responsibility of the relevant package or application.

The core framework does not require an external telemetry service or automatic phone-home mechanism for normal application execution. Applications may explicitly use outbound HTTP, mail, logging, analytics, and other integrations; they must configure and operate those services responsibly.

If you believe you have found a vulnerability, **do not publish it as a GitHub issue or pull request before coordinated disclosure**. Follow the [organization security policy](SECURITY.md), which explains private reporting channels, expectations, and safe testing. Repository-specific security guidance takes precedence where present.

---

## Documentation and contributions

This repository covers governance and the package catalog; it is not the manual for any CitOmni package.

- For an individual package, start with its repository README and `composer.json`.
- For what CitOmni is, the first steps and the cross-cutting concepts, see [citomni/docs](https://github.com/citomni/docs) and the guide trees for [application code](https://github.com/citomni/demo-app) and [provider packages](https://github.com/citomni/demo-provider).
- For coding standards, see the [shared coding and documentation conventions](https://github.com/citomni/docs/blob/main/contribute/CONVENTIONS.md). Current package requirements and implementation take precedence if an older document has not yet been updated.
- For contributions, read the [contribution guide](CONTRIBUTING.md) and the destination repository's specific instructions.

CitOmni's normal implementation style is PHP 8.5+, PSR-1/PSR-4 naming, K&R braces, tabs for indentation, English documentation and PHPDoc, explicit service registration, low runtime overhead, and failures that do not disappear silently. Changes to hot paths should include evidence that they preserve correctness and achieve a worthwhile performance improvement.

---

## About this repository

`citomni/.github` hosts organization-wide GitHub community resources. It is not a Composer framework package.

| File | Purpose |
|---|---|
| [`profile/README.md`](profile/README.md) | Short public presentation on the [CitOmni organization page](https://github.com/citomni). |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution workflow and expectations. |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Community conduct policy. |
| [`SECURITY.md`](SECURITY.md) | Responsible vulnerability reporting and disclosure. |
| [`LICENSING.md`](LICENSING.md) | Licensing overview across repository categories. |
| [`TRADEMARKS.md`](TRADEMARKS.md) and [`NOTICE`](NOTICE) | Trademark ownership, naming, and brand-use notices. |
| [GitHub issue and pull-request templates](https://github.com/citomni/.github/tree/main/.github) | Shared templates for repository collaboration. |

The short GitHub organization profile introduces the framework, and [citomni/docs](https://github.com/citomni/docs) explains what CitOmni is, how to get started and how it works. This README covers the organization's governance and the package catalog.

---

## Licensing

CitOmni repositories may have **different licenses** depending on their purpose and distribution model. The public framework libraries covered above generally use MIT; the `.github` documentation and organization material use Creative Commons Attribution-ShareAlike 4.0. Access-restricted or proprietary packages may use other terms.

Always consult the affected repository's own `LICENSE` for the authoritative grant. The [licensing overview](LICENSING.md) provides additional context.

Copyright permissions are separate from trademark rights. **CitOmni** and the CitOmni logo are trademarks of **Lars Grove Mortensen**. See [TRADEMARKS.md](TRADEMARKS.md) and [NOTICE](NOTICE). Do not imply official endorsement or affiliation without permission.

---

## Author

Developed by [Lars Grove Mortensen](https://github.com/LarsGMortensen) and contributors.

Copyright (c) 2012-present Lars Grove Mortensen and CitOmni contributors. The `.github` repository's documentation is licensed under [CC BY-SA 4.0](LICENSE).

---

**CitOmni - Low overhead. High performance. Ready for anything.**

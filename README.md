# software-implementation-convergence-engine

The Software Implementation convergence engine. Turns the ratified design it builds against into working, tested code, and keeps that code and its dependencies current.

> Decisions are ratified, not standards: each standard is governed by the Decisions that back it, and this engine works under standards whose Decisions are ratified.

## What this is

A convergence engine: standards, guardrails, records and tools that direct AI agents so that independent sessions given the same request reach the same result. This one covers a single discipline, stated above. It is built on the [convergence engine kernel](https://github.com/standards-driven-ai/convergence-engine-kernel), pinned at one commit in `pyproject.toml`, and works on its own: a steward is optional. Standards shared between engines come from [convergence-engine-standards](https://github.com/standards-driven-ai/convergence-engine-standards).

## Documentation index

| Need | Go to |
| --- | --- |
| The engine's identity: slug, name, UUID, purpose, result kinds | `engine.yaml` |
| How agent sessions work here | `CLAUDE.md` |
| The standards a session follows here, and the shapes they apply | `guidelines/registry.md`; `patterns/registry.md` |
| Rulings on how this discipline is practised | `decisions/registry.md` |
| This engine's vocabularies | `registries/registry.md` |
| Open ideas, improvements, gaps and debt | `backlog/README.md` |
| Record shapes (copied from the kernel) | `templates/records/` |
| What every record's header holds, and why | The kernel's [`artifact-types/registry.md`](https://github.com/standards-driven-ai/convergence-engine-kernel/blob/8aba94da8a49884a996b6d50496e5f91123e6578/artifact-types/registry.md) at the pinned commit |
| The terms every engine shares | The kernel's [`registries/terms.md`](https://github.com/standards-driven-ai/convergence-engine-kernel/blob/8aba94da8a49884a996b6d50496e5f91123e6578/registries/terms.md) |
| What lint checks | `.engine-lint.yaml`; run `task lint` |
| Every task | `task --list` |

## Getting started

1. Install git, [uv](https://docs.astral.sh/uv/) and [Task](https://taskfile.dev/).
2. Run `task install`. It installs the kernel's tools at the pinned commit and a pre-commit hook that runs lint. What each agent harness needs installs itself: the repository commits the hooks that start it (the kernel's `guideline:stop-guard` § Installing).
3. Open an agent session in the repository; it starts from `CLAUDE.md`.

## Contribution

In progress. Contributions are not open yet; the organization's [contributing guide](https://github.com/standards-driven-ai/.github/blob/main/CONTRIBUTING.md) says what is welcome now.

## License

Apache License 2.0: [`LICENSE`](LICENSE). `REUSE.toml` declares it for every file.

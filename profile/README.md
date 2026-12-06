<p align="center">
  <img src="https://raw.githubusercontent.com/codepacct/codepact-core/main/assets/codepact-banner.svg" alt="Codepact" width="860">
</p>

# Codepact

Codepact keeps the numeric error interface of a Stellar Soroban workspace
honest. A contract returns a number, a client matches on that number, and a
collision or a silent renumbering breaks the client without breaking the build.

The toolkit makes that interface explicit, checks it in CI, and gives a
maintainer a way to adopt the checks without a red build on day one.

## Why error codes need their own tool

Rust catches duplicate discriminants with E0081, but only after the crate
compiles. It cannot catch two different contracts choosing the same code, and it
cannot tell you that inserting a variant renumbered every code below it. Those
are allocation and review problems, not type errors.

Soroban raises the stakes. Error codes cross the contract boundary, so a change
that looks local is visible to every integrator. A workspace with several
contracts needs a written allocation and a check that enforces it.

## Projects

| Repository | What it does today |
| --- | --- |
| [codepact-core](https://github.com/codepacct/codepact-core) | Node.js analyzer and CLI. Finds duplicate discriminants, cross-contract collisions, range violations and implicit codes. Supports `--json`, `--config`, reviewed baselines, and a `--version` flag. |
| [codepact-action](https://github.com/codepacct/codepact-action) | GitHub Action that annotates findings on the diff, writes a Markdown registry, and accepts a committed baseline so existing findings do not block adoption. |
| [codepact-conventions](https://github.com/codepacct/codepact-conventions) | The seven-rule allocation specification, a JSON Schema, and a validator with `--init`, `--json` and `--strict`. Generates a starter allocation from the enums already in a workspace. |

## How they fit together

1. **Allocate.** Write down which contract owns which block of codes, using the
   convention and the `--init` generator.
2. **Check.** Run `codepact-core` locally or `codepact-action` in CI. Findings
   carry the rule id, the file and the line.
3. **Adopt.** Record existing findings in a baseline. New findings fail; old
   ones stay visible until they are fixed.

## Status

The analyzer is lexical rather than a full Rust front end. That is what lets it
run without a toolchain and on files that do not compile. It also means
unsupported syntax can be missed, so a clean report is not a security audit.

Version `0.2.0` is usable today. Tests run on Node 20 and 22 on Linux, Windows
and macOS. The open issues are the roadmap, and each one states its scope,
acceptance criteria and verification command.

## Contributing

Contributions are welcome. Browse the open issues in
[Core](https://github.com/codepacct/codepact-core/issues),
[Action](https://github.com/codepacct/codepact-action/issues), or
[Conventions](https://github.com/codepacct/codepact-conventions/issues), and
read that repository's contribution and security policies before starting.
Suspected security issues should follow the private reporting guidance.

We are exploring what is possible on Stellar and are happy to share the
journey. The repositories are open to contributions: fixes, tests,
documentation and ideas are all welcome. Every contribution is reviewed with
care, and we appreciate the time and thought behind it.

Every repository uses the MIT license and lands changes through pull requests,
including the maintainer's own.

# Vet Dependencies

An agent skill that checks the exact versions, known vulnerabilities, and upstream support of third-party dependencies before a coding agent uses them.

Use it when adding, upgrading, or installing a package, or when writing a new import—even if the package is already in the lockfile as a transitive dependency. It covers runtime, build, development, test, and optional dependencies.

## Install

From your project directory, run the [skills CLI](https://skills.sh/docs/cli) and select your coding agent:

```sh
npx skills add khizarulhaq/vet-dependencies --skill vet-dependencies
```

## Use

Ask your agent to use `vet-dependencies` before it changes a manifest or import, or runs any code from the candidate package. For example:

> Use `vet-dependencies` before adding an HTTP client. Check whether the standard library is enough. If we need a package, vet the exact resolved version and its new transitive dependencies before editing the manifest.

> Use `vet-dependencies` before importing Pillow. It's already in our lockfile through another package; check whether we should declare it directly and whether the resolved version is suitable.

## What the agent checks

- **Identity and resolution:** Maps an import to its canonical package and registry, then identifies the exact version or commit and the relevant transitive versions. It avoids running unreviewed package code during vetting.
- **Advisories and support:** Checks the project's trusted scanner or a source such as [OSV](https://google.github.io/osv.dev/api/), then looks for upstream support, deprecation, or withdrawal notices. Private package details stay with approved internal sources.
- **Decision and verification:** Proceeds with a verified candidate, checks an alternative, or leaves the change pending with a description of the missing evidence. If the change goes ahead, the agent checks the final resolved versions against what it reviewed.

The agent reports the resolved version, decision, check date, advisory results and scope, and upstream support evidence. “No known applicable advisories found” describes what the checked sources reported; it is not a guarantee that the dependency is safe.

See [SKILL.md](skills/vet-dependencies/SKILL.md) for the full workflow.

## Publishing to skills.sh

The public GitHub repository is `khizarulhaq/vet-dependencies`. The installable skill lives in `skills/vet-dependencies/`; this README is outside the skill directory. To confirm the CLI can discover the published skill without installing it, run:

```sh
npx skills add khizarulhaq/vet-dependencies --list
```

There is no separate leaderboard submission. According to the [skills.sh FAQ](https://skills.sh/docs/faq), skills are listed automatically through anonymous install telemetry. The repository can be installed from GitHub before it appears on the leaderboard.

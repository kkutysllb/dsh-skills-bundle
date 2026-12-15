---
name: release-engineering
description: Use this skill for versioning, changelogs, release notes, packaging, deployment readiness, rollback planning, and release risk checks.
---

# Release Engineering

Ship changes with a clear version impact, reproducible verification, and a rollback path.

## Workflow

1. **Classify the change.** Separate user-visible features, fixes, breaking changes, internal refactors, and docs. Decide the version bump from the project's policy, not from habit.
2. **Verify the artifact.** Run the build, typechecks, relevant tests, packaging/lint gates, and a smoke check of the produced artifact or install path when one exists. Confirm generated output matches source.
3. **Run a release preflight.** Check lockfiles, dependency/peer ranges, migration files, feature flags, config defaults, required secrets, and platform-specific requirements.
4. **Write release notes.** Group by user outcome, call out breaking changes and upgrade steps first, and include only verified facts. Keep internal noise out.
5. **Plan compatibility and migration.** State what happens to existing installations, stored data, configs, and clients. Ensure migrations are ordered and idempotent where required.
6. **Define rollback.** Document how to revert the artifact/version, restore state if the release mutates data, and disable risky behavior with a flag when possible.
7. **Publish and verify.** Push the tag/artifacts through the project's normal channel, confirm the registry/download and install path, and record the exact commands and outcomes.

## Review checklist

- Version, changelog, and release notes agree on impact.
- Build artifacts come from the current source and pass packaging checks.
- Defaults are safe for existing installations.
- Migrations, compatibility, and rollback are explicit.
- Known limitations are documented before shipping.
- Release claims cite commands actually run.

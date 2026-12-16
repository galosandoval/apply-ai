# Apply AI

Read [Apply AI rules](docs/standards/project-overrides.md) first. They take precedence over the shared defaults. Use the references relevant to your change.

- [TypeScript](docs/standards/typescript-style.md) for TypeScript, TSX and test organization.
- [React](docs/standards/react-preferences.md) for components, hooks and UI. Follow [desktop-first layout](.claude/form-factor.md) here.
- [Documentation comments](docs/standards/doc-comments.md) for comments on declarations.
- [Third-party libraries](docs/standards/third-party-encapsulation.md) when considering a wrapper.

Keep local decisions in the project rules. From the galosandoval/skills checkout, run `scripts/sync-standards.sh /path/to/apply-ai --check` to check for drift. Omit `--check` to refresh the generated references and manifest.

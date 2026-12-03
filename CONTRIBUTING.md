# Contributing

Caster is a local-first MLS data pipeline for personal-use MLS
subscribers. Small, focused contributions that improve the pipeline,
docs, or tests are welcome.

## Ground rules

- Keep MLS data local. Do not add cloud sync, public APIs that serve
  listing data, or anything that ships MLS exports off the machine.
- Prefer small pull requests with a clear problem statement.
- Run `bundle exec rspec` before opening a PR.
- See `AGENTS.md` for what the maintainer owns: service object bodies,
  migrations, and test assertions.

## Quick start

Follow the Quick start section in `README.md`.

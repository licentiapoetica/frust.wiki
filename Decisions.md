# Decisions

How f0ckm-rust is built and changed, as decided on 2026-12-03. A decision here holds until a later entry replaces it.

f0ckm is for its maintainer's own sites **and** for other people who install it. Changes have to work for both.

## Contents

- [How changes land](#how-changes-land)
- [Checks on every pull request](#checks-on-every-pull-request)
- [Dependency updates](#dependency-updates)
- [Database changes](#database-changes)
- [Tests with a database](#tests-with-a-database)
- [Updating an install](#updating-an-install)
- [Frontends](#frontends)
- [Rules for new code](#rules-for-new-code)
- [Order of the work](#order-of-the-work)
- [Still open](#still-open)

## How changes land

- Every change goes through a pull request into `main`. Nobody pushes to `main` directly. The owner keeps an admin override for emergencies, such as a hotfix on a live site.
- `main` is protected: a pull request merges only when its checks pass.
- Pull requests are merged with **rebase and merge**, so each logical commit lands on `main` as it was written. Squash merging is turned off.
- Other installs follow `main`. Because every change on `main` has passed the checks, there are no version tags for now. Tags can come later if people need to say which version they run.

## Checks on every pull request

GitHub Actions runs:

- `cargo fmt --check`
- `cargo clippy`, failing on any warning
- `cargo test`, which includes `f0ckm check-frontends`
- the Docker build that `install.sh` uses, as its own job so the fast checks report first

The code gets formatted once, in one commit listed in `.git-blame-ignore-revs`. A `rustfmt.toml` keeps the current long-line style. A few clippy lints that would only cause churn are switched off in `Cargo.toml`: `collapsible_if`, the large error type, and too many arguments.

## Dependency updates

- Safe updates merge automatically once the checks pass. Safe means a patch update, or a minor update of a crate at version 1.0 or above.
- Breaking updates never merge automatically. That covers major updates and every minor update of a `0.x` crate, since `0.29 → 0.30` is breaking in Rust. They stay open with the `needs-port` label until someone ports them: one dependency per pull request, with the code changes and tests.
- Safe updates arrive grouped: one pull request per week each for Rust, npm and Docker.
- A dependency that should never move gets an `ignore` entry in `dependabot.yml`.

An update that needs code changes can't pass the checks, so it can't merge itself.

## Database changes

- A fresh install builds its database from `migrations/f0ckm_schema.sql`, which always holds the complete schema.
- Existing databases are upgraded by **numbered migrations** (`migrations/0001_….sql`, …):
  - each runs exactly once and is recorded in a `schema_migrations` table;
  - each runs in a transaction, unless it starts with a `-- no-transaction` line, for statements that can't run inside one;
  - a failed migration stops startup with a clear error, instead of the server running on half a schema.
- The old list of always-safe startup statements becomes the **baseline**. It keeps running on every start, so installs on any old version still upgrade. It is frozen, and a test fails if it grows.
- A fresh install marks all numbered migrations as done.
- Every database change goes into `f0ckm_schema.sql` **and** a new numbered file, in the same pull request.
- A test proves that "fresh from `f0ckm_schema.sql`" and "old database plus baseline plus numbered migrations" produce the same database.
- The first numbered migration closes gaps found on 2026-12-03:
  - `favorites_private`, `hide_fav_badge`, `user_emoji_favorites` and `sticker_packs` existed only in the schema file, so older installs never got them;
  - `passkey_credentials` had a startup statement but was missing from the schema file.

  The loose, never-run `migrations/*.sql` files are removed.
- Schema changes still have to survive a rolling deploy: add first, use in the next release, drop in the one after (see [[Scaling]]).

## Tests with a database

- Tests that need Postgres create a throwaway database, build it from `f0ckm_schema.sql`, load the edge-case data set, and drop it afterwards. Locally this uses the development Postgres, never the development site's own database. In CI it uses a Postgres container.
- These tests run only when a test database is configured, so `cargo test` still works offline.
- The **edge-case data set** lives in `server/tests/data/edge/`, one SQL file per case, loaded in name order (`010_item_zero.sql`, `020_unrated.sql`, …). A `README.md` there lists the cases. Adding a case means one new file and a test that uses it.
- It starts with these cases:
  - item 0 and item 1
  - slugs on and off
  - items with no rating
  - unlisted, private and admin-only items
  - inactive items
  - expired and burn-after-read items
  - an album
  - a user with a hidden fav badge
  - an anonymous fav
  - items of a deleted user
  - an empty tag context

Why: on 2026-12-03 a bug only happened on a live site, because only its data had an item with id 0. Test data with such cases catches that kind of bug for every install, without copying anyone's real data.

## Updating an install

`install.sh update`:

1. stops if tracked files have local changes (`config.yaml` is ignored by git, so it never blocks an update);
2. runs `git pull --ff-only`;
3. rebuilds the image and restarts with `docker compose up -d`, which means a few seconds of downtime;
4. prints the old and the new commit.

## Frontends

All five frontends (f0ckm, w0bm, f0ckv2, f0ckgle, f0ckyou) are the same tier. The joke frontends are built to the same quality and get the same care: every page and every feature, in every frontend, as set out in `views/frontends/README.md`.

## Rules for new code

The rules for new code in [[Scaling]] become binding. CLAUDE.md lists them next to the schema and design rules.

## Order of the work

Each step is its own pull request, in this order:

1. CI, the one-time formatting and the clippy cleanup
2. the GitHub settings: protection, rebase-only merging, Dependabot auto-merge and grouping
3. the test database and the edge-case data set
4. numbered migrations and the gap fix
5. `install.sh update`
6. CLAUDE.md: the scaling rules, the new schema rule and the pull request workflow

## Still open

These are for a later session:

- the split between `config.yaml` and the settings in the database, as other admins see it
- what working without JavaScript and five frontends cost each new feature
- the single live socket and the in-memory caches, beyond what [[Scaling]] covers
- observability: logs, metrics and errors

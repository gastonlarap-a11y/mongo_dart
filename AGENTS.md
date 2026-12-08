# mongo_dart

A fork of [mongo-dart/mongo_dart](https://github.com/mongo-dart/mongo_dart), the MongoDB driver in
pure Dart. In the local checkout `origin` is this fork and `upstream` is the original.

## Rules

- **This fork's `main` is not upstream's.** It carries `AGENTS.md` and `CLAUDE.md`, which upstream
  does not have. A branch meant for a pull request upstream is cut from `upstream/main`, never
  from `main`, and `main` is never merged into it.
- **`fix/cosmos-vcore-compatibility` is never rewritten.** It is the head of upstream pull request
  [#406](https://github.com/mongo-dart/mongo_dart/pull/406), and `manga-tracker-mobile` pins its
  commit `b8d0a6a` in `pubspec.yaml` until that fix is published. No rebase, no force push, no
  merge from `main`, and the branch is not deleted while either still depends on it.

<!-- dev-harness:agreement:start -->
<!-- Written by `harness repo adopt` from dev-harness/standards/agreement.md. Edit it there, then adopt again. -->

## Working agreement

- **Language**: talk to the person in Spanish; code, identifiers, comments, commit messages and
  config files are in English.
- **Authorship**: commits, pull requests and issues carry only the person's identity — no
  co-author trailer, no "generated with" footer, no AI attribution anywhere.
- **Publishing**: commit, push, open or merge a pull request only when the person orders it; then
  on a branch, with Conventional Commits (`feat|fix|refactor|test|chore(scope): message`).
- **No cost**: nothing that costs money — a paid API key, credits, a plan, paid CI minutes —
  unless the person said so first.
- **Verify before you say**: run this repository's own checks and report what they really
  printed; name what stayed unverified.
- **Look it up, or ask**: for a third-party API read its official documentation instead of
  trusting memory; when a request can be read two ways, ask.

<!-- dev-harness:agreement:end -->

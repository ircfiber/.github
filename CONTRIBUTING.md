# Contributing to IRC Fiber

Start with the README and any contribution instructions in the affected repository. For account or network help, use [support](https://ircfiber.com/support). Report vulnerabilities [privately](https://github.com/ircfiber/.github/blob/main/SECURITY.md), not in an issue or pull request.

## Choose a project

- [Android](https://github.com/ircfiber/android) for the native Android client.
- [Engine](https://github.com/ircfiber/engine) for IRC connections, capabilities, reconnects, and replay.
- [Common](https://github.com/ircfiber/common) for the shared models, storage, and service protocol.

Search existing issues first. If you're unsure where a problem belongs, describe it to [support](https://ircfiber.com/support) rather than opening duplicate issues.

## Report a bug or propose a change

Describe what you were trying to do, the smallest reproducible example, and what you expected instead. Include app and platform versions. Use test data: remove credentials, private messages, and identifying details from logs and screenshots.

For a feature, explain the use case and where the current workflow falls short. Discuss large changes before implementing them, especially changes to stored data or the protocol between services.

## Open a pull request

1. Create a topic branch from the current default branch. Use a fork if you don't have write access.
2. Keep the change focused. Follow the project's formatting and build instructions. Include a regression test for a bug when practical.
3. Run the relevant tests. For UI changes, check the affected screens and include a redacted screenshot. For shared contracts, describe compatibility with existing readers and writers.
4. Explain what changed, why, and how you verified it. Link the related issue and call out any migration or rollout requirements. Flag checks you couldn't run.

Workflows on external pull requests may wait for maintainer approval. Please respond to review comments in the pull request so others can follow the decision.

## Review evidence

Use a pull request for every default-branch change. Check the entire diff and CI results:
the local 7B reviewer samples patches, never runs the PR, and cannot approve it.
A clean sample is not a guarantee. Do not merge while **Review evidence** is
missing, pending or failing, even on private repositories without branch rules.

For each outstanding review ID in the **Pull request feedback** run summary,
read the suggestion and verify it against the latest code. A maintainer with
write access submits one **Comment** review per ID on the current head
(**Files changed → Review changes → Comment**, or `gh pr review --comment`).
This is a review, not a conversation comment or an approval.

For a real bug, reproduce it, add a failing regression test, fix the bug, push
and rerun the test. Then record the actual observations in this format:

```text
Review: 123456 fixed
Evidence: The empty archive returned no rows and indexing row zero raised IndexError.
Test: tests/test_archive.py
Before: FAIL test_empty_archive raised IndexError on the original revision.
After: PASS test_empty_archive returned the expected empty list on the new revision.
```

`Test` must name a test file with additions in this PR (or an added inline
D/Rust test). For a false positive use `dismissed`; for existing coverage
use `covered`. Name an exact changed path, explain why and cite the check:

```text
Review: 123456 covered
Source: src/archive.py
Evidence: The guard on line 42 returns before indexing an empty archive.
Result: test_empty_archive passed against this head without a change.
```

For forks, dependency bots and changes without a usable text patch, submit
`Review: manual checked` with `Evidence:` and `Result:` lines describing the
independent review and verification. Never run untrusted code with write credentials.
Use specific evidence, not an acknowledgement. The gate checks the reviewer,
revision, fields and changed paths; humans must verify the claims and test results.

Rerun **Pull request feedback** after submitting decisions. A new commit
requires fresh decisions. Identical repeated findings need only the first ID.

The [code of conduct](https://github.com/ircfiber/.github/blob/main/CODE_OF_CONDUCT.md) applies throughout the review process.

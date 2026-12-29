# Contributing to IRC Fiber

Start with the README and any contribution instructions in the affected repository. For account or network help, use [support](https://ircfiber.com/support). Report vulnerabilities [privately](https://github.com/ircfiber/.github/blob/main/SECURITY.md), not in an issue or pull request.

## Choose a project

- [Android](https://github.com/ircfiber/android) for the native Android client.
- [Engine](https://github.com/ircfiber/engine) for IRC connections, capabilities, reconnects, and replay.
- [Common](https://github.com/ircfiber/common) for the shared models, storage, and service protocol.

Search existing issues first. [Good first issues](https://github.com/issues?q=org%3Aircfiber%20is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) are small, scoped ways to get started. Comment on one before beginning to avoid duplicate work. For general questions, use [Discussions](https://github.com/ircfiber/.github/discussions). Keep account and connection details in [private support](https://ircfiber.com/support).

## Report a bug or propose a change

Describe what you were trying to do, the smallest reproducible example, and what you expected instead. Include app and platform versions. Use test data: remove credentials, private messages, and identifying details from logs and screenshots.

For a feature, explain the use case and where the current workflow falls short. Discuss large changes before implementing them, especially changes to stored data or the protocol between services.

## Open a pull request

1. Create a topic branch from the current default branch. Use a fork if you don't have write access.
2. Keep the change focused. Follow the project's formatting and build instructions. Include a regression test for a bug when practical.
3. Run the relevant tests. For UI changes, check the affected screens and include a redacted screenshot. For shared contracts, describe compatibility with existing readers and writers.
4. Explain what changed, why, and how you verified it. Link the related issue and call out any migration or rollout requirements. Flag checks you couldn't run.

Workflows on external pull requests may wait for maintainer approval. Please respond to review comments in the pull request so others can follow the decision.

The [code of conduct](https://github.com/ircfiber/.github/blob/main/CODE_OF_CONDUCT.md) applies throughout the review process.

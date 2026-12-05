# Contributing to EasyP

Thanks for taking the time to help. This guide applies to every repository in the [easyp-tech](https://github.com/easyp-tech) organization unless the repository has its own `CONTRIBUTING.md`.

## Questions

Ask in the [Telegram chat](https://t.me/easyptech). Usage questions get a faster answer there than in an issue.

## Bugs and feature requests

Open an issue in the repository the problem belongs to. If you are not sure which one, use [easyp](https://github.com/easyp-tech/easyp/issues).

A bug report is easiest to act on when it has:

- the version you run (`easyp --version`, an image tag or a commit);
- your `easyp.yaml`, `easyp.gen.yaml`, and `protobuf.mod`, or the smallest part of them that still shows the problem;
- the `.proto` input, cut down as far as you can;
- what you expected and what happened, with the full error text.

Do not report security problems in public issues. See [SECURITY.md](SECURITY.md).

## Pull requests

1. For anything larger than a small fix, open an issue first so the approach can be agreed before you write the code.
2. Fork the repository and create a branch from the default branch.
3. Add or update tests for the behaviour you change.
4. Run the tests and the linter the repository uses in CI, and make sure they pass.
5. Keep the pull request to one change, and say in its description what it does and why.

## License

By contributing you agree that your work is released under the license of the repository you contribute to.

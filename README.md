# kernel-test-data
reporting data for kernel-test repository

## Secret scan before a push

This repo is public and gets direct pushes, so a hook scans every pushed commit for secrets. Turn it on once per clone
(needs [gitleaks](https://github.com/gitleaks/gitleaks#installing); without it the push is blocked):

```sh
git config core.hooksPath .githooks
```

A real secret: remove it from the commits, and rotate it if it was pushed. A false alarm: add an exception to
`.gitleaks.toml` and push that first, on its own.

# Go Style Guide

Read the [Go Style Guide](style.md), adapted from the
[Uber Go Style Guide](https://github.com/uber-go/guide).
Edit `src/`, run `make` to regenerate `style.md`, and `make lint` to check it is current.

## Use as a Codex skill

The repository root is the `go-guide` skill: [SKILL.md](SKILL.md) tells Codex when
to apply the guide and which sections of `style.md` to read. The guide stays in
one place; there is no separate skill copy to keep in sync.

From this checkout's root, install it for your user with a symlink:

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$(pwd)" "$HOME/.agents/skills/go-guide"
```

Codex supports [local skills and symlinked skill folders](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).
The symlink uses this checkout, so local edits and pulled updates are available
without reinstalling. Keep the checkout at the linked location.

Invoke it in Codex with, for example:

```text
$go-guide Review this Go package for naming, error handling, and goroutine lifecycle issues.
```

Codex can also select the skill automatically for relevant Go tasks. If it does
not appear, restart Codex.

After these skill files are committed and pushed, others can install a snapshot
by asking Codex:

```text
$skill-installer Install the skill at the repository root of https://github.com/pakka-papad/go-guide as go-guide.
```


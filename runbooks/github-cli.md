# GitHub CLI

GitHub CLI is installed locally, without sudo:

```bash
~/.local/bin/gh --version
```

The binary is linked at:

```text
/home/grig/.local/bin/gh
```

The installed release directory is:

```text
/home/grig/.local/opt/gh_2.95.0_linux_amd64
```

## Authentication

Use browser/device flow:

```bash
gh auth login --hostname github.com --git-protocol ssh --web
```

When asked whether to upload the SSH public key, choose `Skip` if the current SSH key already works for Git pushes.

Verify:

```bash
gh auth status
```

## Typical Commands

Create a private repo from an existing local repository:

```bash
gh repo create NekhGrig/<repo-name> --private --source . --remote origin --push
```

Create a public repo:

```bash
gh repo create NekhGrig/<repo-name> --public --source . --remote origin --push
```

View repo:

```bash
gh repo view --web
```


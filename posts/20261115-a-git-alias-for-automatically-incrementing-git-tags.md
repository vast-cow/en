---
title: "Automatically increment Git tags with a Git alias"
description: "This article introduces how to configure a Git alias that automatically detects existing tags and creates a new tag with the patch version incremented to the latest version. It also supports creating a tag with a specified commit ID."
pubDatetime: 2026-11-15T22:16:00+09:00
---
When managing a project with Git, there are times when you need to add tags like `v1.2.3`.

Each time, checking the existing tags, finding the latest version, incrementing the patch version by 1, and creating a new tag is a bit tedious.

So, let's create a Git alias called `git tag-bump` that lets you **create a tag for the next version with a single command.**

We'll also make it possible to tag not only the current `HEAD`, but also any arbitrary commit by specifying a commit ID.

## What we want to do

For example, suppose the following tags exist.

```text
v1.0.0
v1.2.3
v1.2.9
v1.2.10
```

In this state, running:

```bash
git tag-bump
```

will create `v1.2.11`, which is the patch version of the latest `v1.2.10` incremented by 1, at the current `HEAD`.

Also, by specifying a commit ID, you can tag any arbitrary commit.

```bash
git tag-bump a1b2c3d
```

If no matching version tags exist, it will create `v0.0.1` as the first tag.

## Registering the Git alias

Add the following to your `.gitconfig`.

```ini
[alias]
    tag-bump = "!f() { \
        target=${1:-HEAD}; \
        if git tag --points-at \"$target\" | \
            grep -Eq '^v[0-9]+\\.[0-9]+\\.[0-9]+$'; then \
            echo 'Skip: version tag already exists'; \
            return 0; \
        fi; \
        tag=$(git tag -l \"v*.*.*\" --sort=-version:refname | \
            awk -F. '/^v[0-9]+\\.[0-9]+\\.[0-9]+$/ {print $1 \".\" $2 \".\" ($3+1); exit}'); \
        git tag \"${tag:-v0.0.1}\" \"$target\"; \
    }; f"
```

That completes the setup.

## Usage

In your target Git repository, run the following commands.

```bash
# Create a tag at the current HEAD
git tag-bump

# Create a tag at a specific commit ID
git tag-bump a1b2c3d

# Create a tag at the previous commit
git tag-bump HEAD~1

# Create a tag at the tip of the main branch
git tag-bump main
```

As the argument, you can use not only a commit ID but also a branch name or a revision reference like `HEAD~1`.

You can verify the created tags with the following command.

```bash
git tag -l 'v*.*.*' --sort=-version:refname
```

## How it works

If we rewrite the registered Git alias as a standalone shell script, it looks like this.

```bash
f() {
  tag=$(
    git tag -l "v*.*.*" --sort=-version:refname |
      awk -F. '/^v[0-9]+\.[0-9]+\.[0-9]+$/ {
        print $1 "." $2 "." ($3+1);
        exit
      }'
  )

  git tag "${tag:-v0.0.1}" "${1:-HEAD}"
}

f "$@"
```

Let's go through it step by step.

### 1. List tags matching the version format

```bash
git tag -l "v*.*.*"
```

This lists tags that match the pattern `v*.*.*`.

### 2. Sort in version order

```bash
git tag -l "v*.*.*" --sort=-version:refname
```

`version:refname` is a sorting method provided by Git that takes version numbers into account.

The leading `-` specifies descending order.

```text
v1.2.10
v1.2.9
v1.2.3
v1.0.0
```

With normal string sorting, `v1.2.9` may be considered greater than `v1.2.10`, but with version sorting, they are ordered by numeric value.

Note that `version:refname` is not a strict SemVer parser, but it is suitable for formats like `v数字.数字.数字` used here.

### 3. Increment the patch version

```bash
awk -F. '/^v[0-9]+\.[0-9]+\.[0-9]+$/ {
  print $1 "." $2 "." ($3+1);
  exit
}'
```

We use `awk` to increment the patch part of the tag by 1.

`-F.` tells `awk` to treat `.` as the field separator.

For example, for `v1.2.10`:

| Field | Value |
|---|---|
| `$1` | `v1` |
| `$2` | `2` |
| `$3` | `10` |

With `$3+1`, the patch version is incremented, and `v1.2.11` is printed.

Also, since the regular expression only targets formats like `v1.2.3`, pre-release tags such as `v1.2.3-rc.1` are excluded.

The `exit` ensures that only the first valid tag found in descending version order is processed.

### 4. Store the generated version in a variable

We use shell command substitution `$(...)` to store the generated version in the variable `tag`.

```bash
tag=$( ... )
```

For example, if the latest tag is `v1.2.10`, the variable `tag` will contain `v1.2.11`.

If no matching tags exist, it will be an empty string.

### 5. Specify the initial tag and target commit

Finally, we pass the generated version and target commit to `git tag`.

```bash
git tag "${tag:-v0.0.1}" "${1:-HEAD}"
```

This uses shell parameter expansion.

`${variable:-default}` is a syntax that uses the default value when the variable is unset or empty.

| Parameter expansion | Role |
|---|---|
| `${tag:-v0.0.1}` | Specifies the new tag name. If empty, uses `v0.0.1` |
| `${1:-HEAD}` | Uses the first argument as the target commit. If not specified, uses `HEAD` |

For example, with the latest tag at `v1.2.10`,

```bash
git tag-bump
```

will internally execute the following command.

```bash
git tag v1.2.11 HEAD
```

On the other hand, if you specify a commit ID,

```bash
git tag-bump a1b2c3d
```

internally it becomes:

```bash
git tag v1.2.11 a1b2c3d
```

Also, if no matching version tags exist and no argument is specified,

```bash
git tag v0.0.1 HEAD
```

will be executed.

This allows you to handle creating the first tag and tagging arbitrary commits.

## Why prefix the Git alias with `!`

Git aliases are typically used as abbreviations for Git subcommands.

For example,

```bash
git config --global alias.st status
```

After this setting, `git st` will execute `git status`.

On the other hand, prefixing with `!` allows the alias to be executed as a shell command rather than a Git subcommand.

Since we use pipes, `awk`, and command substitution here, we prefix it with `!`.

Also, by defining and calling the shell function `f()`, we can refer to arguments passed to the Git alias using `$1` and so on.

```bash
!f() { ... }; f
```

This allows arguments passed like `git tag-bump a1b2c3d` to be used as the target commit within the function.

## Caveats

There are a few things to keep in mind when using this alias.

- **Only local tags are targeted**: If you haven't fetched remote tags, run `git fetch --tags` beforehand.
- **All tags in the repository are targeted**: The version number is determined based on the maximum version among all matching local tags, regardless of the specified commit or branch.
- **By default, it creates a lightweight tag**: If you need annotated tags, you'll need to modify the command to use `git tag -a` and similar.
- **Pushing the tag is a separate step**: Since the new tag is created locally, you'll need to run something like `git push origin v1.2.11` to push it to the remote.
- **Major / minor versions are not changed**: It always increments only the patch part of the latest version.
- **Be careful with concurrent execution by multiple people**: Since the same version number could be created by different people, it's recommended to fetch the latest remote tags before releasing.

## Summary

By combining Git's built-in `--sort=-version:refname` and `awk`, you can automate tag incrementing without depending on external version management tools.

Once you've set up the Git alias, your routine operation is just this.

```bash
git tag-bump
```

If you want to tag an arbitrary commit, just add an argument.

```bash
git tag-bump a1b2c3d
```

If no matching version tags exist, `v0.0.1` will be created automatically, so you can use it as-is even in a new repository.

It's a small automation, but it's convenient because it reduces the repeated operations during releases.

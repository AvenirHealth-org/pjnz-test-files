# PJNZ Test Files

A collection of test PJNZ files for use across projects via Git submodule.

## Contents

| Directory | Description |
|-----------|-------------|
| `goals/`  | Goals PJNZ files |

Additional directories (e.g. `aim/`) will be added over time.

---

## Using this repo as a Git submodule

### Adding to a new project

```bash
# Add the submodule (clones into a subdirectory of your choice)
git submodule add git@github.com:AvenirHealth-org/pjnz-test-files.git <local-name>

# Commit the submodule reference
git add .gitmodules <local-name>
git commit -m "Add pjnz-test-files submodule"
```

### Cloning a project that already has this submodule

```bash
# Option 1: clone with submodules in one step
git clone --recurse-submodules <your-project-url>

# Option 2: if you already cloned without submodules
git submodule update --init
```

### Updating the submodule after this repo changes

```bash
# Pull the latest commit from this repo into your project
git submodule update --remote <local-name>

# Commit the updated reference
git add <local-name>
git commit -m "Update pjnz-test-files submodule"
```

---

## Using only a subset of files (sparse checkout)

Git submodules always fetch the full repository, but you can use **sparse checkout** to populate only the directories you need in the working tree. This is useful if you only want, for example, the `goals/` files.

After adding the submodule, run the following inside the submodule directory:

```bash
cd test-files   # or wherever you placed the submodule

git sparse-checkout init --cone
git sparse-checkout set goals
```

This leaves only the `goals/` directory on disk. To add more directories later:

```bash
git sparse-checkout add aim
```

To go back to a full checkout:

```bash
git sparse-checkout disable
```

> **Note:** Sparse checkout affects the local working tree only. The `.gitmodules` reference in the parent project is unchanged, so other contributors can still use a full checkout if they prefer.

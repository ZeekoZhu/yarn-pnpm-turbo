# Turborepo + Yarn v4 (nodeLinker: pnpm) Issue

## Issue Description

When using Yarn v4 with `nodeLinker: pnpm`, Turborepo is unable to find the locally installed `turbo` package and falls back to using the globally installed version, which can cause unexpected behavior.

## Reproduction Steps

1. Clone this repository
2. Run `yarn install` to install dependencies
3. Run `yarn turbo-version`

## Expected Behavior

The command should use the locally installed turbo version (^2.5.6) without any warnings.

## Actual Behavior

```
WARNING  No locally installed `turbo` found in your repository. Using globally installed version (2.5.6), which can cause unexpected behavior.

Installing the version in your repository (^2.5.6) before calling `turbo` will result in more predictable behavior across environments.
2.5.6
```

## Configuration

- **Yarn version**: 4.9.4
- **Turbo version**: ^2.5.6
- **nodeLinker**: pnpm
- **Package manager**: yarn@4.9.4

## Files

- `package.json`: Contains turbo dependency and script
- `.yarnrc.yml`: Configured with `nodeLinker: pnpm`

## Root Cause

The per-platform packages as linked in `(realpath node_modules/turbo)/../node_modules`, but the code [here](https://github.com/vercel/turborepo/blob/6d0af4b5c0fb0377feae1f38f445fd7115f17fe1/crates/turborepo-lib/src/shim/local_turbo_state.rs#L47) searches the wrong location for yarn (pnpm linker).

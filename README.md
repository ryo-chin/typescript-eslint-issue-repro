# typescript-eslint createIsolatedProgram fallback bug reproduction

Minimal reproduction for a bug where `createIsolatedProgram` fallback is incorrectly triggered when using `projectService` + `vue-eslint-parser` v9 in `singleRun` mode.

## Repro Steps

```bash
npm install
CI=true npx eslint --no-cache src/App.vue
```

**Expected:** Rule reports `Unexpected nullish value in conditional. The condition is always false`.

**Actual:** Rule reports `This rule requires the 'strictNullChecks' compiler option to be turned on to function correctly`.

## Verification

Running with `singleRun` disabled produces the correct result:

```bash
TSESTREE_SINGLE_RUN=false npx eslint --no-cache src/App.vue
```

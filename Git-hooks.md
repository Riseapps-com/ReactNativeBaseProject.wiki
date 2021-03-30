# 🤔 Intro
In order to check the code hygiene before git actions, git hooks are implemented. It uses [husky](https://github.com/typicode/husky) and [lint-staged](https://github.com/okonet/lint-staged) under the hood.

# 🐶 Husky configuration

| Hook | Action |
| :--- | :--- |
| `pre-commit` | `lint-staged` |
| `pre-push` | `yarn verify` |

# 🔨 Scripts

| Script | Description |
| :--- | :--- |
| `verify` | Compiles typescript files, runs the linter and executes unit tests. |
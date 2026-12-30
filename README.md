# detect-nodejs-package-manager-action

[![Test](https://github.com/g1eny0ung/detect-nodejs-package-manager-action/actions/workflows/test.yaml/badge.svg)](https://github.com/g1eny0ung/detect-nodejs-package-manager-action/actions/workflows/test.yaml)

GitHub Action to auto-detect package manager for nodejs.

This action is mainly useful for action authors who want to automatically detect
the nodejs package manager used by the user's project. E.g. a `create-*` starter kit
that generates actions for users, in the past, you would have to prepare some templates
and then generate values based on the package manager used by the user,
and eventually output a usable action. Now you can combine this action and generate the final file directly.

## Usage

The action uses the first matching lockfile in the working directory.

| Lockfile (in priority order) | Package manager |
| --- | --- |
| `bun.lock` | `bun` |
| `pnpm-lock.yaml` | `pnpm` |
| `yarn.lock` | `yarn` |
| `package-lock.json` | `npm` |

If none of these files exist, it defaults to `npm`.

```yaml
jobs:
  detect:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Detect package manager
        uses: g1eny0ung/detect-nodejs-package-manager-action@v1
        with:
          env-name: PM
      - run: echo "Detected $PM"
```

## Inputs

| Name                | Description                                                                                               | Required | Default |
| ------------------- | --------------------------------------------------------------------------------------------------------- | -------- | ------- |
| `working-directory` | The working directory to detect package manager                                                           | `false`  | `.`     |
| `env-name`          | An output env variable that contains the package manager name, see [Env name](#env-name) for more details | `false`  | `""`    |

## Env name

Set `env-name` to make the result available as an environment variable in subsequent steps.
The `package-manager` output is available even when you omit `env-name`.

```yaml
- uses: actions/checkout@v7
- name: Detect package manager
  id: package-manager
  uses: g1eny0ung/detect-nodejs-package-manager-action@v1
- run: echo "Detected ${{ steps.package-manager.outputs.package-manager }}"
```

## License

Under the [MIT License](./LICENSE).

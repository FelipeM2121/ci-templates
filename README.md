# ci-templates

Workflows reutilizables de GitHub Actions para mis proyectos. Se escriben una vez aquí y cada repo los llama con pocas líneas.

| Workflow | Para qué |
|---|---|
| `node-ci.yml` | `npm ci` + lint + build (+ tests opcionales) en Node 22 |
| `python-ci.yml` | `pip install` + pytest en Python 3.12 |

## Uso

`.github/workflows/ci.yml` en el repo que quieras validar:

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
permissions:
  contents: read
jobs:
  ci:
    uses: FelipeM2121/ci-templates/.github/workflows/node-ci.yml@v1
    # with:
    #   lint-command: ""            # saltar lint
    #   lint-blocking: false        # mostrar errores de lint sin hacer fallar el CI
    #   working-directory: backend  # proyecto en una subcarpeta
    #   test-command: npm test
```

## Versiones

Los repos usan la etiqueta `v1`. Para un cambio compatible, mueve la etiqueta:
`git tag -f v1 && git push -f origin v1`. Para un cambio incompatible, crea `v2`.

# renovate-config
Renovate GitHub-hosted Presets.

Use as follows:
```
{
  "extends": [
    "github>domaframework/renovate-config"
  ]
}
```

A change of `default.json` on the default branch affects every repository that extends it.
Put rules that apply to all repositories here, and only rules specific to one repository in its own `renovate.json`.

Validate a change as follows:
```
npx --package renovate -- renovate-config-validator --strict --no-global default.json
```

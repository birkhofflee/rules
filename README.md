# Rules

This repo hosts split tunnel configurations for [Surge](https://nssurge.com/) and [Clash](https://github.com/MetaCubeX/mihomo).

## Example Usage

### Surge

In the Surge configuration, refer to the [Ruleset](https://manual.nssurge.com/rule/ruleset.html) as such:

```
[Rule]
RULE-SET,https://fastly.jsdelivr.net/gh/birkhofflee/rules@main/scholar.list,Scholar,extended-matching
```

### Clash

In the Clash configuration, declare a [Rule Provider](https://wiki.metacubex.one/config/rule-providers/) and reference it in rules:

```yaml
rule-providers:
  scholar:
    type: http
    behavior: domain
    format: text
    url: "https://fastly.jsdelivr.net/gh/birkhofflee/rules@main/scholar.txt"
    path: ./ruleset/scholar.txt
    interval: 86400

rules:
  - RULE-SET,scholar,Scholar
```

jsDelivr is used as a CDN to optimise access in China.

## Credits

For more community-maintained rulesets, refer to:

- https://github.com/dler-io/Rules
- https://github.com/Sukkaw/Surge
- https://github.com/Loyalsoldier

## Contributions

You're welcome to submit PRs.


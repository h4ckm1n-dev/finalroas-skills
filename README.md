# finalroas-skills

Agent skills for [FinalROAS](https://whop.com/apps/app_yIaAQQJzrImvwt) — churn-adjusted
ad attribution for Whop creators. They teach an agent *how* to read the
FinalROAS MCP tools, which matters more than the tools themselves: an agent
that does not know a ratio rests on three conversions will confidently
recommend a budget change.

```bash
npx skills add h4ckm1n-dev/finalroas-skills
```

| Skill | Teaches |
|---|---|
| `finalroas-analysis` | The order of operations — `attribution_coverage` first, always; what "true ROAS" means; how to read cohorts |
| `finalroas-scaling` | The scale / hold / kill decision matrix, churn-adjusted |
| `finalroas-diagnose` | The debugging ladder when the numbers look wrong |

Requires the MCP server: [finalroas-mcp](https://github.com/h4ckm1n-dev/finalroas-mcp).

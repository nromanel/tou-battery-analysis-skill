# TOU + battery analysis skill

A portable [Agent Skill](https://agentskills.io/specification) that tells an AI agent how to compare household electricity costs on a flat rate versus a time-of-use (TOU) plan, and whether a partial-home battery backup is worth buying.

It does **not** include anyone’s bills, interval data, or address. You bring your own files when you run an analysis.

## What you get

A markdown report with:

- Current annual electricity cost (from bills and from interval data)
- Cost if you switch rate plans, add a battery, or both
- ROI, simple payback, and 10-year cash for each pack size
- An operating plan: when to charge, when to discharge, and which loads belong on the inverter

## What to provide

| Input | Required? | Examples |
|---|---|---|
| Energy bills | Yes, or a clear annual $ / kWh stand-in | 12 months of PDF statements |
| Energy consumption | Yes | 15-minute or hourly import / use CSV |
| Utility rate plans | Yes | All-in ¢/kWh by period, or tariff text |
| Solar generation | Optional | Produce / export columns, or a separate CSV |
| Battery hardware and prices | Optional | Inverter model, kWh options, installed cost |

If you do not specify hardware, the skill starts from this baseline:

- 1× EG4 6000XP inverter (6000 W)
- 2× Eco-Worthy 48 V 100 Ah rack batteries (10 kWh / 200 Ah)
- Starter cost **$3200**
- Each additional **5 kWh costs $800**

## Install

Copy the `tou-battery-analysis` folder into your agent’s skills directory. The folder name must stay `tou-battery-analysis` (it matches the skill `name`).

Common locations:

```text
.agents/skills/tou-battery-analysis/     # cross-client project skill
<your-agent>/skills/tou-battery-analysis/  # that product’s personal or project skills
```

The folder contains:

```text
tou-battery-analysis/
  SKILL.md
  references/reference.md
```

Then ask the agent to analyze your bills, usage, and rate plans (or invoke the skill by name if your host supports that).

## Privacy

Do not commit bills, interval CSVs, or address / utility account details to this repository or to a fork. The skill tells the agent to omit town, utility name, and tariff codes from any public write-up unless you ask for them.

## License

Use and adapt freely. Hardware prices and default models are starting points, not quotes.

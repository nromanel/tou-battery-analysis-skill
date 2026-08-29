---
name: tou-battery-analysis
description: >
  Analyze household electricity bills, interval usage, optional solar, and
  utility rate plans to compare flat vs time-of-use (TOU) bills and size a
  partial-home battery backup. Computes current annual cost, bill change from
  a rate-plan switch and/or battery, dispatch hours, which loads to put on the
  inverter, daily charge window, and ROI / payback. Use when the user provides
  energy bills, consumption data, or rate plans, or asks about TOU, peak
  shaving, battery backup economics, EG4, Eco-Worthy, or whether extra battery
  capacity is worth buying.
compatibility: >
  Host-agnostic Agent Skill. Needs file access to bills and usage data.
  Python 3 is recommended for interval simulation. PDF text extraction is
  optional; ask for extracted text or CSV if PDFs cannot be read.
---

# TOU + battery bill analysis

This is a portable [Agent Skill](https://agentskills.io/specification). Follow it on any host. Do not assume a particular product, UI, or tool names.

Repeatable study: current annual electric cost vs a different rate plan and/or a partial-home battery. Always include **ROI**.

## Inputs (required vs optional)

Collect files the user attached or that exist in the working directory, plus anything stated in the prompt. Do not invent missing rates.

| Input | Required? | Typical files |
|---|---|---|
| Energy bills | Yes (or a clear annual $ / kWh substitute) | PDF statements |
| Energy consumption | Yes | 15-min or hourly import/use CSV |
| Utility rate plans | Yes | User-stated all-in ¢/kWh, or tariff text |
| Solar generation | Optional | Produce / export columns, or a separate solar CSV |
| Battery hardware + prices | Optional | See default below |

If the user does not provide any details about the battery system they plan to use, start from a baseline system that includes 1 eg4 6000XP inverter (with 6000w capacity) and 2 Eco-worthy 48v 100ah rack batteries (Total 10kwh / 200Ah capacity). Total cost of this starter system is $3200. Every additional 5kwh battery will cost $800.

If the user *does* give inverter model, pack sizes, SOC limits, efficiency, or prices, use theirs and drop the default.

Ask only when blocked: missing rates, missing usage, or no way to reconstruct a year of bills. If PDFs cannot be parsed in this environment, ask for extracted text, a CSV of bill lines, or typed totals.

## Workflow

Copy and track:

```
- [ ] 1. Inventory files and parse bills
- [ ] 2. Normalize interval usage (solar optional)
- [ ] 3. Encode rate plans (flat + TOU periods)
- [ ] 4. Baseline annual cost on current plan
- [ ] 5. TOU with no battery
- [ ] 6. Hardware limits + which loads fit the inverter
- [ ] 7. Dispatch simulation by pack size
- [ ] 8. ROI / payback / 10-year cash
- [ ] 9. Operating plan (charge / discharge / loads)
- [ ] 10. Deliver the markdown report
```

Use whatever file read, write, and local-command tools the host provides. Prefer a short local Python simulation for interval dispatch when a runtime is available; otherwise compute from hourly or daily aggregates and state the approximation.

### 1. Bills

Extract per statement: period dates, kWh in, kWh out, electric $ before special credits, EV or other program credits, service charge, net-meter bank if shown.

Build a **current-plan annual electric $** from the last complete 12 bills when possible. Separately compute a **modeled** annual $ from intervals × stated rates (include monthly service). Show both. Do not mix gas into electric totals.

If an EV off-peak credit (or similar) is ending, headline **with credit** and **after credit ends**.

### 2. Intervals

Prefer 15-minute import / export / consumed / produced. Convert Wh → kWh.

Classify every interval into the utility’s TOU periods (off / mid / on, or the plan’s names). Apply weekday vs weekend and published holidays.

If solar is absent, treat produced = export = 0. If solar is a **line-side tap** the user will not rewire, do not model DC coupling. A load-side battery still changes the utility meter: serving subpanel load reduces import or raises export.

### 3. Rates

Use **all-in ¢/kWh** the user provides when they give them (supply + delivery + riders). Otherwise sum tariff components and say so.

Model each plan’s true net-metering rules. Many TOU solar tariffs keep **separate kWh banks per period**. Leftover at the anniversary true-up is usually wholesale (~3¢/kWh), not retail. Credits do not move backward to unpaid winter months.

Flat (non-TOU) typically has one bank. Midday solar can cancel evening kWh. That is why TOU with no battery often **raises** the bill when solar is mid-peak and evening is on-peak.

### 4. Baselines

Always report:

1. Current plan, actual bills (and with/without expiring credits)
2. Current plan, modeled from intervals
3. Alternate plan, no battery

If (3) is worse than (2), say **do not enroll until a battery is dispatching**. Note any 12-month bill-protection guarantee.

### 5. Hardware and loads

Inverter continuous kW is a hard cap (default 6 kW). Two large ACs + house often will not fit; one AC + living loads often will.

**Put on the inverter** (high on-peak kWh, modest kW): one HVAC zone (the larger on-peak one), fridge, lights, receptacles, furnace blower.

**Leave on the main panel**: second AC, range/oven, EV, dryer, other 240 V spikes. Those loads steal battery kWh and trip the inverter. Shift them in time (cook after on-peak, charge EV off-peak) instead of moving them.

Estimate subpanel load from intervals + any appliance runtimes. A simple split: measured AC kW + a living-load cap (~1.5–2 kW), residual spikes = range/EV.

### 6. Dispatch simulation

Defaults unless the user specifies otherwise:

- Round-trip AC–AC **88%** (√0.88 each way), or the inverter’s published charge/discharge efficiencies
- Cycle **10–90% SOC** unless the user gives a window (e.g. 10–92%)
- Charge **only in the cheapest period** (usually 12am–6am). Do not “soak” solar into the pack while mid-peak credits still offset other mid-peak import — off-peak grid kWh are cheaper than giving up a 26–27¢ credit
- Discharge **on-peak first**, only into inverter loads (or raise meter export by taking those loads off the grid). Never grid-sell more than the subpanel is using unless the user has sell-back enabled
- Use leftover capacity on mid-peak **only while that period’s annual (or contract-year) bank is still a net buy**. Stop when extra discharge would create leftover credits that true-up cheap
- Season the clock: in solar-rich months, start discharge at the on-peak window; in import-heavy winter, leftover after on-peak can start earlier (e.g. noon) **if** on-peak is reserved
- Recharge every night. Weekend cycling does not steal Monday on-peak. Weekends still have no on-peak: use the same clock only if mid-peak kWh would otherwise be billed

Simulate each offered pack: default 10 kWh, then +5 kWh steps at $800 each (15, 20, …) until incremental payback is clearly poor or the mid-peak bank would flip to surplus.

Nameplate is not delivered kWh. Delivered ≈ usable × discharge efficiency.

### 7. ROI (required)

For each pack vs the right baseline (usually **current plan after expiring credits**):

- Annual bill $
- Annual savings $
- Incremental hardware $ (starter $3200 includes the first 10 kWh; extra 5 kWh = $800, unless the user priced it)
- Simple payback = hardware $ / annual savings
- 10-year cash = 10 × savings − hardware (undiscounted)

If they already own the starter pack, incremental ROI is only on added modules.

Flag a **solar-gap breach**: extra capacity that turns a mid-peak (or flat) net buy into leftover true-up credits. Shallower cycling is a valid reason to buy more kWh **only if** they cap usable kWh (SOC window or charge target) so they do not dump surplus credits.

### 8. Operating plan (required)

State in clock times, not slogans:

- **Charge daily:** period and hours (default 12:00am–6:00am)
- **Discharge:** hours by season, weekdays vs weekends, and whether to reserve kWh for on-peak
- **SOC:** min / max
- **Loads on inverter / loads on main**
- **Do not:** e.g. noon discharge in solar-surplus months; EV on the inverter

## Output

The required deliverable is a **markdown report** (in the reply, and written to a `.md` file when the host can write files). Use exact dollars and cents on annual totals. Optional: a standalone `.html` file if the user wants to share the report. Do not require a host-specific UI, canvas, or proprietary artifact.

Lead with the recommendation (enroll or not, which pack, payback). Then use these sections:

```markdown
# [Household or study title] — TOU + battery analysis

## Recommendation
- Enroll in TOU? yes/no and when
- Pack size and hardware $
- Annual savings vs current plan (after expiring credits)
- Simple payback and 10-year cash

## Current annual cost
- 12-bill total (with / without expiring credits)
- Modeled current-plan total from intervals

## Rate plan and battery scenarios
| Scenario | Annual $ | vs current after credits |
|---|---|---|
| Current plan, no battery | | |
| Alternate plan, no battery | | |
| Alternate + 10 kWh | | |
| Alternate + 15 kWh | | |
| … | | |

## ROI
| Pack | Hardware $ | Annual savings | Payback | 10-year cash |
|---|---|---|---|---|
| 10 kWh | 3200 | | | |
| +5 kWh | +800 | incremental vs 10 kWh | | |

## Operating plan
- Charge: hours, every day
- Discharge: hours by season, weekday vs weekend, reserve rule
- SOC min / max
- On inverter: …
- On main panel: …
- Do not: …

## Notes
- Net-metering rule used (one bank vs per-period banks)
- True-up rate and anniversary month
- Solar present or not; line-side tap or not
```

For a public export, omit utility name, town, and tariff code unless the user asks. Say “Utility”, “flat rate”, and “TOU”.

## Reference

Net-meter banks, true-up sequencing, dispatch pitfalls, and default hardware notes: [references/reference.md](references/reference.md)

# TOU + battery — method notes

Read this when modeling net metering, dispatch, or ROI. Keep SKILL.md’s defaults unless the user overrides them. Host-independent: formulas and clocks only; no product-specific UI.

## Default hardware (no user spec)

- Inverter: 1× EG4 6000XP, **6000 W** continuous AC
- Batteries: 2× Eco-Worthy 48 V 100 Ah rack = **10 kWh / 200 Ah**
- Starter cost: **$3200**
- Each extra **5 kWh: $800**
- Typical usable: 10 kWh at 10–92% ≈ 8.2 kWh stored; 15/20 kWh at 10–90%
- Delivered to house ≈ stored × discharge efficiency (~93% if 88% RTE split equally)
- One AC (~2 kW) + living loads (~1.75 kW) usually fits 6 kW. Two ACs + house usually does not.

## Interval classification

For each timestamp:

1. Map local hour to off-peak / mid-peak / on-peak (or the plan’s names).
2. On-peak is often weekdays only, excluding utility/PJM holidays. Confirm holidays for the study year.
3. Off-peak is often a night window (e.g. 12am–6am). Everything else is mid-peak.
4. Summer vs winter rate months (e.g. Jun–Sep vs Oct–May) change ¢/kWh, not always the clock.

Sum **import** and **export** separately by period. House **consumed** and solar **produced** are for load-split and solar-gap, not for the bill if the meter is import/export.

## Net-meter banks

**One bank (typical flat rate):**

```
billed_kWh = max(0, import − export)   # over the true-up year
leftover   = max(0, export − import)
bill       = billed_kWh × flat_rate + service − leftover × trueup_rate
```

**Separate banks (typical TOU solar):**

```
for each period p in {off, mid, on}:
    billed_p   = max(0, import_p − export_p)
    leftover_p = max(0, export_p − import_p)
bill = Σ billed_p × rate_p + service − Σ leftover_p × trueup_rate
```

Credits in one period **cannot** cancel another. Midday export does not pay for 4–9pm import.

**Intra-year sequencing:** if the utility zeros a bank when it hits zero and does not apply later surplus backward, model monthly running balance per period. A winter mid-peak deficit stays billed even if March has surplus. Cash leftover only at the anniversary (often March).

True-up leftover is usually **wholesale (~3¢/kWh)**, not retail. Creating leftover on purpose destroys value.

## Battery vs the meter

A load-side battery serving inverter-backed loads:

- When the house would have been **importing**: import falls by the AC delivered.
- When the house would have been **exporting** (solar > house): export **rises** by the same amount. That is not charging from solar. Charging is a separate action (grid or AC-coupled solar).

Charge energy at the meter = AC kWh into the inverter (includes charge losses). Discharge energy at the meter = AC kWh out.

```
stored_kWh     = charge_ac × η_charge
delivered_ac   = stored_kWh × η_discharge
RTE            = η_charge × η_discharge   # default 0.88
```

Do **not** charge from solar while mid-peak (or flat) credits still offset other import in that bank. Off-peak grid kWh at ~10¢ plus RTE losses still beat giving up a ~27¢ mid-peak credit.

## Dispatch order

1. Charge only in the cheapest window, every night, up to SOC max (or a lower target if avoiding surplus credits).
2. Reserve enough SOC for the next **on-peak** weekday window, sized to inverter load × hours × 1/η_discharge, capped at usable.
3. Discharge during on-peak (weekdays; also weekends if the user wants a simple clock and mid-peak would otherwise bill).
4. After on-peak is covered, leftover SOC may discharge mid-peak **only if** the contract-year mid-peak bank is still a net buy after the extra export/import shift.
5. Stop mid-peak discharge when further kWh would become leftover true-up.

### Seasonal clocks (typical 3-period solar TOU)

| Season | Charge | Discharge start | Why |
|---|---|---|---|
| Solar-rich (often Mar–Sep) | 12am–6am | On-peak start (e.g. 4pm), every day | Midday already exports; noon discharge steals on-peak kWh |
| Import-heavy (often Oct–Feb) | 12am–6am | Earlier (e.g. noon), **hold** reserve for weekday 4–9pm | Mid-peak is a real buy |

**10 kWh** often cannot both noon-shave and cover on-peak. Prefer **4–9pm year-round**. Optional 9pm–midnight only in winter if SOC remains.

**15 kWh** can hold ~7 kWh for on-peak and still noon-shave in winter.

Do not enroll in TOU until the battery is actually following this clock.

## Load split

Estimate **on-inverter kWh** in each interval:

```
ac_kw          = from runtime × nameplate, or measured
living_cap_kw  = ~1.75   # fridge + lights + receptacles + blower
subpanel_kw    = min(inverter_kw, ac_on_inverter + min(residual, living_cap))
```

Residual above `living_cap` in cooking hours is range — leave on the main panel.

Pick the HVAC zone with **more on-peak kWh**, not just more annual hours.

## Pack sizing and solar-gap

After applying the recommended clock:

```
physical_mid_net = import_mid − export_mid     # after battery
```

- Still a buy (`> 0`) → extra 5 kWh may close more of the gap (good if payback < ~4 years).
- Surplus (`< 0`) → that extra capacity is creating ~3¢ leftover. Either do not buy it, or buy it for backup/shallower cycles and **cap usable kWh** (SOC window or charge target) so the clock does not dump the surplus.

Shallower cycling on a larger pack (e.g. 20 kWh nameplate, ~12 kWh usable) is backup insurance, not extra arbitrage, unless they raise the usable window.

## ROI formulas

```
savings_vs_baseline = baseline_annual_$ − scenario_annual_$
payback_years       = hardware_$ / savings_vs_baseline
ten_year_cash       = 10 * savings_vs_baseline − hardware_$
```

**Baseline for “should I buy this?”:** current plan **after** any expiring credits (EV off-peak, promotional). Also show vs current-with-credits so they see the near-term cash flow.

**Baseline for “is extra 5 kWh worth $800?”:** next-smaller pack on the same rate plan, same clock.

Service charge is usually unchanged. Include it in every total so bill $ matches a statement.

## Bills vs model

Bills include weather, true-up timing, prorated periods, and credits the interval file may miss. Prefer:

- **Headline current $** = sum of 12 statements
- **Comparisons** = same interval year × each tariff/dispatch, plus leftover at the stated true-up rate

If the modeled current plan is far from the bills, find the missing credit or period before trusting TOU deltas.

## Public report

The shareable form is markdown or standalone HTML — not a host-specific artifact. Sanitize: no address, town, utility name, or tariff code. “Utility”, “flat rate”, “TOU”. Do not publish bill PDFs or raw interval CSVs unless the user asks.

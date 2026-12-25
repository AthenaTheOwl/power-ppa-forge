# power-ppa-forge

Three hyperscalers want power off the same 1,000 MW reactor. None will tell the
others how much it needs or what it would pay. Those are the two facts a lender
needs and the two facts a competitor must never see. power-ppa-forge runs the
auction that clears the megawatts while keeping both facts sealed.

## What it does

A single buyer can anchor a reactor. Meta signed for the output of Constellation's
Clinton plant for 20 years starting in June 2027. This simulator asks what happens
when no buyer wants the whole plant and each wants to keep its load profile private.
[Clinton agreement, June 2025](https://about.fb.com/news/2025/06/meta-constellation-partner-clean-energy-project/)

power-ppa-forge is the mechanism that breaks it: a multi-buyer Vickrey-style
auction over one long-duration asset, with a bounded leak on what each buyer's bid
reveals. It ships as a runnable simulator, a mechanism spec, and a white paper
tested against matched two-, three-, and four-offtaker fixtures on the same
notional 1 GW SMR. The receipt each
buyer gets back discloses its own id, win or loss, allocation, payment, and one
aggregate complementarity number, never anyone's price, never anyone's load shape.

### What the public deals buy

| Buyer and asset | Public terms reviewed through December 25, 2026 | What the MW count |
|---|---|---|
| Amazon / Comanche Peak, Texas | The December 11 order approved net metering for a planned load of about 1,200 MW | After energization, Amazon must fully curtail when ERCOT issues the emergency instruction specified in Condition 1. The deadline is 30 minutes, reducible to 10 with written confirmation of capability. Condition 3 prohibits this load from participating in ERCOT or transmission/distribution demand-response programs. [PUCT order, pp. 19–20](https://interchange.puc.texas.gov/Documents/59399_106_1708981.PDF#page=20) |
| Meta / Constellation, Clinton | 1,121 MW from June 2027 for 20 years | Output from a plant already in service, including a planned 30 MW increase. [Constellation, June 3, 2025](https://investors.constellationenergy.com/node/9241/pdf) |
| Amazon / Talen, Susquehanna | Up to 1,920 MW through 2042, with the full quantity expected by 2032 | A staged purchase of existing output. [Talen filing, June 11, 2025](https://ir.talenenergy.com/static-files/90cce90c-e281-42c6-b686-ed6010dd8699) |
| Amazon / Constellation, Calvert Cliffs | 690 MW under a 20-year agreement | Only 190 MW is planned new generating capacity, expected in 2030–32. The plant's output flows into PJM. [Constellation, September 30, 2026](https://investors.constellationenergy.com/node/10256/pdf) |
| Amazon / Vistra, Beaver Valley | 1,872 MW for 20 years, starting January 1, 2027 and reaching the full amount by January 1, 2029 | Output from two reactors already in service. A separate 12-unit, 960 MW small modular reactor plan at the site is at the feasibility stage. Amazon would sign for that power only after a feasibility determination. [Vistra 8-K, December 21, 2026](https://www.sec.gov/Archives/edgar/data/0001692819/000114036126048913/ef20088225_8k.htm) · [Vistra release](https://www.sec.gov/Archives/edgar/data/0001692819/000114036126048913/ef20088225_ex99-1.htm) |
| Meta / Vistra, TerraPower and Oklo | Up to 6.6 GW by 2035 across three partners | Portfolio target covering existing generation, uprates and reactors in development. [Meta, January 9, 2026](https://about.fb.com/news/2026/01/meta-nuclear-energy-projects-power-american-ai-leadership/) |

At Calvert Cliffs, treating the whole contract as new build would add 500 MW to
the expansion on paper. At Beaver Valley, counting the feasibility study as contracted
would add 960 MW with no final decision to build. None of these announcements
publishes the competing bids or lender equity terms needed to estimate the simulator's financing result.

## Try it

One command, no setup, no keys. It reads the committed run and prints the result:

```bash
python -m power_ppa_forge show
python -m power_ppa_forge show --run runs/v0_2offtakers
python -m power_ppa_forge show --run runs/v0_4offtakers
```

```
power-ppa-forge - multi-buyer PPA syndication, run v0-baseline-3eac2d52
scenario v0_1gw_3offtakers | mechanism multi-buyer-vickrey-bounded-leak

1000 MW allocated across 2 winning offtaker(s); 1 offtaker(s) cleared no capacity. portfolio complementarity 0.945 (1.0 = perfectly flat combined load).

offtaker              allocated   clearing price   annual payment
-----------------------------------------------------------------
mesa_ai                   500MW $      85.83/MWh $       345.9M/yr
northstar_compute         500MW $      85.99/MWh $       346.5M/yr
harbor_cloud                0MW       (no clear)                -

capital headline: bounded-leak Vickrey cuts required equity from 42% to 34% (8 pts) on a $7.4B project - $592M less equity to syndicate (notional v0.1).
receipts disclose only id, win/loss, allocation, payment, and aggregate complementarity - never bid prices or load shapes.
```

Two buyers split the 1,000 MW; the third walks away with a receipt that proves it
lost without proving anything else. The 8-point equity cut is the whole argument:
lenders can underwrite multi-counterparty offtake without bilateral NDA chains.

## The right not to run

A buyer can now bid the right not to run. An offtaker that agrees to shed part of
its load during the asset's stress hours gets credit for it in the score, and its
receipt still reveals nothing about its load shape. In the curtailable fixture,
harbor_cloud offers to shed 30% from 17:00 to 21:00 and takes mesa_ai's 500 MW:

```bash
python -m power_ppa_forge show --run runs/v0_curtail
```

The weight on that credit is notional and flips the auction by itself somewhere
between 6 and 8, so [the mechanism spec](mechanism/MECHANISM-v0.md) publishes the
sweep. Each winner pays its critical value, the lowest bid that still wins with
its credit counted: harbor_cloud bids $86/MWh and pays $85.44. And v0 prices the
promise, not delivery on it: nothing dispatches, meters or penalizes the shed.
Without the curtailment fields, the score is exactly the one the other fixtures use.

## Live demo

A Streamlit page (`streamlit_app.py`) renders the three-offtaker baseline interactively:
allocation metrics, the ranked offtaker table, and the capital headline. It reads
the committed `runs/v0_baseline/` directly: no network, no secrets. The CLI exposes
all three cohort sizes; the browser remains the canonical baseline view.

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

Deploy on Streamlit Community Cloud: New app -> repo `AthenaTheOwl/power-ppa-forge`,
branch `main`, main file `streamlit_app.py`.

<!-- live-url: -->

## How it connects

power-ppa-forge sits where four things the others already do meet:

- [sealed-bid-sourcing](https://github.com/AthenaTheOwl/sealed-bid-sourcing): the
  PSI / MPC primitives that bound how much a bid leaks.
- [interconnect-alpha](https://github.com/AthenaTheOwl/interconnect-alpha):
  capacity-price calibration data, so the clearing prices aren't invented.
- [grid-silicon](https://github.com/AthenaTheOwl/grid-silicon): the asset side,
  scoring whether the generation behind the auction is real or a form.
- [agent-notary-layer](https://github.com/AthenaTheOwl/agent-notary-layer): the
  receipt schema that makes the auction audit trail hold up.

## Run it in full

```bash
# validate the canonical scenario
python -m power_ppa_forge validate

# inspect the matched cohort-size fixtures
python -m power_ppa_forge show --run runs/v0_2offtakers
python -m power_ppa_forge show --run runs/v0_4offtakers

# regenerate the canonical run artifacts and capital-impact report
python -m power_ppa_forge simulate --out runs/v0_baseline
python -m power_ppa_forge simulate --scenario scenarios/v0_1gw_3offtakers_curtail.json --out runs/v0_curtail
python -m power_ppa_forge capital-impact --out reports/capital_impact.md
```

The committed run produces `reports/capital_impact.md`: the allocation table, the
capital-structure delta, and the leakage-receipt check.

## Layout

```
power_ppa_forge/      package: cli, simulator, scoring, models
mechanism/            MECHANISM-v0.md + leakage_bounds.yaml
paper/                the white paper
scenarios/            matched 2-, 3-, and 4-offtaker benchmark instances, plus a curtailable 3
schemas/              scenario.schema.json
runs/                 matched run artifacts; v0_baseline is the 3-buyer case, v0_curtail its curtailable twin
reports/              capital_impact.md + .jsonl
specs/  docs/  tests/
```

## License

MIT. See [LICENSE](LICENSE).

## Method update

[October method update: Complementary load shapes need a coincident delivery test](docs/curtailment-delivery.md).

# Deere & Company: Technical Supplement

> **AI-Assisted Case Study**: This case study was developed with AI assistance using the Agentic AI Case Study Development methodology (4.5.0). All quotes and data points have been sourced from published materials, some accessed through library subscriptions. This case is intended for classroom discussion and is not intended to serve as an endorsement, source of primary data, or illustration of effective or ineffective management.

*Bracketed numbers refer to sources in the Additional Sources document.*

---

## 1. Key Technology Concepts

**Machine vision on a sprayer.** See & Spray was introduced in 2021. Cameras mounted on the sprayer's boom scan more than 2,100 square feet of crop per second at up to 15 mph. Onboard processors decide whether each plant is a crop or a weed and open individual nozzles only over weeds [#35]. In a May 2026 podcast, Hindman described 36 cameras and nine embedded GPUs on a boom up to 120 feet wide [#1]. The vision technology came from Blue River Technology, which Deere bought in 2017 [#18].

**Edge computing.** The AI runs on the machine, not in a data center. Hindman said the processors must be hardened to survive shock, vibration and temperatures that such chips would not normally withstand [#1].

**Green-on-brown vs. green-on-green.** Deere's Australian See & Spray Select uses *green-on-brown* technology to identify living green plants in fallow fields. *Green-on-green* capability targets weeds within a growing crop. In Australia, Deere added it with See & Spray Generation 2 in 2026 [#7].

- Deere's Australian See & Spray Select system is green-on-brown and reports 74% average savings [#7].
- Deere's U.S. savings figures cover in-crop spraying in corn, soybeans and cotton [#35].

Savings figures from the two modes should not be compared directly.

**Product tiers.**

- *See & Spray Ultimate* has a dual-tank system and a 120-foot carbon-fiber boom, so a residual herbicide can be broadcast while post-emergence herbicide is targeted [#35, #14].
- *See & Spray Premium* can be added to many existing Deere sprayers as a "Precision Upgrade" [#35]. Arkansas researchers describe it as the more affordable and more widely adopted option there [#14].

**Sensitivity setting.** Farmers choose how aggressively the system sprays.

- A low setting sprays only larger weeds and saves more herbicide in the short run.
- In Deere-funded Arkansas trials, a low setting raised Palmer amaranth populations by 280% a year, because missed weeds went to seed [#14].
- The researchers recommended the high setting in most cases [#14].

The setting is a trade-off between today's savings and future weed pressure. It also affects herbicide resistance.

**The data flywheel.** Images from machines working in customers' fields, including weeds the system missed, are used to retrain the models [#34]. In 2023 Hindman described the idea in an interview (machine transcript, checked against audio): "that data flywheel for us is just beginning to start because we started to field these machines" [#34]. Deere's 2027 See & Scout update will stream weed-pressure maps and stand counts from the same cameras into farmers' accounts [#12].

**Connectivity and the Operations Center.** Deere's digital services depend on machines staying connected. Deere estimated in 2024 that about 30% of U.S. farmed acres lacked sufficient connectivity, the gap its Starlink satellite deal was meant to close [#23]. Data flow into the John Deere Operations Center, a free account where farmers store field data [#24].

Deere tracks usage with several measures [#4]:

- **Engaged acres:** more than 530 million.
- **Highly engaged acres:** more than 200 million. These are acres where customers record "multiple passes of activity and data on the same field."
- **Monthly active digital users:** more than 500,000.

**Generative AI.** JD, launched in 2026, is a large-language-model assistant that answers farmers' questions from the data in their Operations Center accounts [#24].

---

## 2. Industry Economics

**Herbicide is a large, variable cost.** Arkansas researchers used an average post-emergence herbicide cost of $20 per acre in their state-level estimates [#14]. Their peer-reviewed paper put broadcast post-emergence costs at $227.22 per hectare in its trials [#15]. Savings therefore depend on herbicide prices as well as on the share of the field left unsprayed.

**Measured savings per acre.**

| Study | Funding | Savings | Per-acre value |
|---|---|---|---|
| Iowa State, 2024, 5 soybean fields | Independent | 43.9–90.6% (avg. 76%) | $15.70 [#36] |
| U. of Arkansas, 2022–2024 | Deere/Blue River and United Soybean Board | 43–59% | $30.49 per season [#14] |
| Deere, U.S. fleet, 2025 | Company-reported | nearly 50% | not reported [#6] |

**Payback depends on scale.** With a $25,000 upgrade, the Arkansas team estimated payback after 819 acres. With a $75,000 upgrade, payback came after 2,460 acres [#14]. Montana State's extension calculator asks farmers for acreage, chemical costs, application rates and weed coverage. It notes that many smart sprayers must run more slowly than conventional ones [#37].

*Worked example (case writer's calculation from the figures above):* At Iowa State's $15.70 average saving, a farmer needs about 1,600 sprayed acres a season to save $25,000.

**Pricing models compared [#12, #6].**

| Model | Farmer pays | Who carries the risk of a weedy year |
|---|---|---|
| Application Savings Guarantee | $5 per unsprayed in-crop acre; fallow passes at no additional cost ($1 per acre in 2025 [#6]) | Deere: fewer unsprayed acres means lower fees |
| Unlimited license | $28,000 upfront for unlimited annual use | Farmer: fixed cost whatever the savings |
| Free tools (JD, See & Scout) | Nothing now | Deere: revenue depends on later upgrades |

**Adoption follows farm size.** USDA survey data show that at least half of large row-crop farms use yield maps, soil maps, variable-rate technology or guidance systems. Fewer than 25% of the smallest farms use any of them, except in cotton [#11]. Purdue researchers found that farms using bundles of precision tools were more technically efficient than non-adopters [#17]. The *New York Times* reports that AI tools are used mostly on large farms that can spread the cost over more acres [#33].

**The farm cycle.** In McKinsey's 2026 survey, 16% of farmers named equipment as the first spending they would cut, and 36% named it as the first they would fund when profits recover [#10]. New tractor list prices rose at least 60% in eight years [#30].

---

## 3. Competitive Landscape

**Deere's position.** In 2024 Deere sold about 60% of the high-horsepower tractors used in the U.S. and Canada [#23]. It reports more than 1.2 million connected machines [#4].

**Rival targeted-spray systems.** Iowa State lists One Smart Spray (a BASF–Bosch venture) and Greeneye Technology alongside See & Spray [#36].

**Data platforms.** Jason Berg, an Iowa farmer who uses mostly Deere equipment, keeps his farm data with Ag Leader Technology [#24]. Deere's Operations Center says it accepts data from other brands [#24].

**AI start-ups.**

- Deere acquired Orchard AI, maker of the Canary agent (about $100 per acre a year), in November 2026 [#33].
- Bonsai, run by a former Deere employee, is developing a lower-cost autonomous tractor [#33].

**Buyer behavior.**

- 17% of farmers use generative AI, but only 4% pay for it [#10].
- In McKinsey's 2026 survey, the influence of sales reps on purchases fell 11 percentage points globally [#10].

**Limits of this section.** The sources compiled for this case do not include performance or price data for any rival spray system. They also do not cover Deere's major equipment competitors' precision-technology offerings. Students should not assume See & Spray's savings are better or worse than rivals' without such data.

---

<!-- pagebreak -->

## 4. Glossary

| Term | Meaning | Source |
|---|---|---|
| Broadcast spraying | Applying herbicide across an entire field | [#14, #35] |
| Targeted spraying | Applying herbicide only where weeds are detected | [#14, #35] |
| Residual herbicide | Pre-emergence herbicide, applied at or before planting | [#14] |
| Post-emergence herbicide | Herbicide applied after weeds have emerged | [#14] |
| Seedbank | Weed seeds in the soil; escapes that go to seed add to it | [#14, #15] |
| Engaged acres | Deere's metric for land where customers use its digital tools | [#4] |
| Early Order Program | Sales incentive program that lets customers order equipment well before use, to secure production slots | [#4] |
| SaaS | In Deere's filings, "Solutions as a Service," including subscription models | [#3] |
| Precision Upgrade | Deere's option to add See & Spray Premium to existing sprayers (model year 2018 or newer) | [#35] |

---

## About This Case

**Prepared for**: ITEC-617, Kogod School of Business, American University, Fall 2026  
**Development methodology**: Agentic AI Case Study Development Starter Kit 4.5.0  
**AI tools used**: Claude (Anthropic), via Claude Code  
**Source verification**: Quotes and data traced to dated sources; independent checks December 13–14, 2026, final pass December 14 (see quality reports). Hindman quotes [#1, #34] checked against audio by the author, December 14, 2026.  
**Date completed**: December 14, 2026

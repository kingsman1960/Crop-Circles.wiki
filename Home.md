# Crop Circles – Field Shift Kraichgau

**See what threatens your field, and decide with your neighbours.**

Crop Circles is a web platform for sugar-beet farmers and their advisors in the Kraichgau, the loess hills around Heilbronn in Baden-Württemberg. It turns NASA satellite data and German field records into plain answers to three questions:

- How do heat, drought, downpours and the reed planthopper hit *my* field?
- What should I grow after sugar beet?
- Which fields in the region should switch crops so that everyone's beet is safer?

It was built for the **NASA Space Apps Challenge 2026**, challenge *"Field Shift: Adapting Farms with NASA Data"*. The demo covers three real field blocks near Eppingen, Bad Rappenau and Schwaigern, and the region around them. The interface is available in English and German.

![Our region](images/region.png)

## The finding in one sentence

The reed planthopper (*Pentastiridius leporinus*) spreads SBR and Stolbur in sugar beet. Its young spend the winter in winter wheat sown right after beet, then fly to the beet around them. **If the best-placed fifth of these "nursery" fields switched to another crop, the region's beet would get about a third less planthopper pressure.** Across the seasons 2018–2025 and flight distances of 0.25–1 km, the reduction is 32–45 %. Switching the same area at random removes only about a fifth.

**And the nursery effect is visible from space.** On 3,476 declared beet parcel-seasons 2023–2025, beet next to a nursery lost more canopy between June and late summer than beet next to other wheat (NDRE −0.03, p < 0.001, every index and every season). The decline fits a flight distance of 250–350 m best – the planner's distance is measured, not assumed. See [[How it works|How-It-Works]] §1b.

So the planthopper is a neighbourhood problem: one farm changing its rotation alone hardly helps, but a coordinated plan does.

## Who it is for

| who | uses it for |
|---|---|
| **Sugar-beet farmers** | on the phone in the yard or at the desk: the risks on their own field and their rotation options, in plain words |
| **Advisors and sugar-company field staff** | the regional plan, the list of fields to switch for the growers' meeting, and every source behind it |
| **Judges and demo audience** | one path from overview to recommendation in three minutes |

## In this wiki

- [[Platform tour|Platform-Tour]]: the five pages and what each one answers
- [[How it works|How-It-Works]]: the planthopper model, risk levels, rotation scores, satellite checks, and the limits
- [[Data|Data]]: where the numbers come from
- [[Architecture and development|Architecture-and-Development]]: how the code is organised, how to run it, how to contribute

> The platform supports a farmer's decision; it does not make it for them. It makes no yield, profit or pest forecasts; the region test is an exposure–symptom association, not a diagnosis.

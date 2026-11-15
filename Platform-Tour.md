# Platform tour

The platform has six pages: **My field**, **What to grow**, **Our region**, **Neighbours**, **How we know** and **About**. The platform pages need a sign-in; the demo accounts are listed on the sign-in card. The language switch (Deutsch / English) sits in the top right corner. `?lang=de` in the URL also works; without it, the browser's language is used.

Every page follows the same writing rules. Every number comes with what it means (a level, a comparison such as "7 of the last 10 years", or a fraction such as "about a third less"). Units are the ones farmers use (litres per m², days, hectares). Every chart names its unit, source and period. Technical terms stay in *How we know* and in tooltips.

## About

The landing page. It explains what the platform does, who it is for, and the four steps of using it, with screenshots. The button **Open the platform** leads to *My field*.

## My field

![My field](images/field.png)

Pick one of the three demo fields (F1 near Eppingen, F2 near Bad Rappenau, F3 near Schwaigern). The page answers: *what threatens the crops on this field, and what helps?*

- **Four risk cards:** the planthopper and rubbery beet (SBR), soil washing away, dry summers and heat. Each card has a level (low / medium / high), the numbers for this field in plain words, what helps, and the source. The planthopper level compares the field with the rest of the Kraichgau and names the nurseries touching the block; the weather levels are how often something happened in the last 10 years, with a range, not a forecast.
- **Best match:** the rotation that fits the field best under standard priorities, with a link to *What to grow*.
- **What grows on your block:** a map of the parcels with the crops the farmers declared, a year switch, and an optional layer showing where soil washes away most easily.
- **Your soil:** fine soil (silt), water storage in the top metre, slope, and erosion class.
- **This season, seen from space:** satellite pictures show which of last year's beet parcels became planthopper nurseries this season, and which parcels carry beet now. This is a year before the official crop map comes out.
- **The numbers behind this**, in tabs:
  - *Weather over the years*: heat days, frost, dry spells, downpours and water balance per year, with the trend, the summer green since 2001 and the ECOSTRESS water stress.
  - *When the soil is bare*: crop stages against the downpour months, the share of the field measured bare from space, and whether parcels had a green cover crop over winter.
  - *What grew here*: crops on the block per year since 2017, and what followed sugar beet.
  - *Is the soil drier than usual?*: soil-moisture anomalies, and the soil right now against the same days in earlier years.
  - *Satellite or weather station?*: NASA POWER and GPM IMERG compared with the nearest DWD station.
  - *What if it gets warmer?*: a what-if with +1 / +2 °C and drier springs.
- **Page to print:** everything on the page in words, as one page for the advisor.

## What to grow

![What to grow](images/grow.png)

The page answers: *what should I grow after sugar beet on this field?*

- **What matters to you?** Five criteria, each set to *not*, *important* or *very important*: keeping the soil on the field, water in dry months, nitrogen for the next crop, stopping the planthopper, and steady income.
- **Ranked options:** the current rotation (S0) against the alternatives S1–S3, plus field pea (S4) on request. The ranking updates with every answer.
- **A card for every option:** why it is on the list, what the data shows for this field, what you gain, how it scores (five dots per criterion, compared with today), what we don't know yet, and what to check with an advisor. Each card has a monthly bare-soil calendar for that rotation.
- **The neighbourhood note:** how much of the planthopper pressure on this field comes from the farmer's own block. Usually almost none; it flies in from the fields around.

### Plan 2026–2030 on your fields

At the bottom of the page, the farmer plans the coming years on their own block.

- **Plan year:** 2026 to 2030, one map per year. A ✓ marks a saved year. Each year's plan is the history of the next, so the earlier year comes first.
- **Shape the plots:** the map starts from the block's FIONA plots. *Cut* draws a line across plots (double-click or Enter cuts, Esc cancels), *Merge* joins plots that touch (shift-click to select several), *Undo* steps back. Areas stay true; pieces under 0.05 ha are refused.
- **Paint crops:** pick a crop from the drop-down (sugar beet, winter wheat, barley, maize, peas or potatoes; each shows its family and its climate fit for this field). Every plot is then coloured by how that crop fits its rotation: red breaks a rule, light red is possible with a risk, green is a good fit. Hovering shows the reason, for example "beet cyst nematodes build up". Click a plot to plan the crop there, click again to take it back. Faded colours are last year's crop, solid ones the plan.
- **Neighbours on the map:** the parcels around the block, faded and dashed (view only), and the planthopper's flight range (0.5 km). In 2026, last season's beet parcels show as likely nurseries; later years are grey, because nobody knows yet what the neighbours will grow.
- **Save and share:** *Save plan* stores the year's plan. Other farmers' saved plans appear on the map without names, as outlines and crops only, and count with their real crops in the planthopper pressure.

### Your plan against the best match

Under the planner map, the farmer's plan and the best-matching ready-made rotation are compared over the same three years on the same plots, on six criteria weighted by the priorities at the top of the page: keeping the soil on the field, water in dry months, nitrogen for the next crop, stopping the planthopper, steady income and following the rotation rules.

- A plot left unpainted in the first year counts as green fallow; an unpainted later year is filled in from the best match and marked *auto*. Bold marks where the plan differs.
- The planthopper and income scores include the pressure from neighbouring nurseries.
- The page warns when land has no crop, and when fallow alone makes the plan score as well as the best match: fallow earns nothing.

## Our region

The page answers: *which wheat-after-beet fields should switch, and to what?*

- **The headline:** how many hectares of last year's beet grew winter wheat this season, and how much pressure switching the right fields would remove compared with switching at random.
- **One question:** how many of these fields switch (1 in 10, 1 in 5, 3 in 10, or half).
- **Key numbers:** hectares followed by wheat, number of nursery fields, fields that switch, the reduction in pressure, and how many beet fields remain under high pressure.
- **The map:** every nursery and beet field in the region, before and after the switch. Clicking a dot opens that parcel's story: its rank, its pressure now and after, and every crop since 2017.
- **The demo fields:** pressure on F1–F3 now and after the switch.
- **What the switched fields grow:** pea where soil washes away easily, soybean where it is flat but holds little water, maize where it is flat and holds water well.
- **The switch list:** the fields to switch, most important first, with the crop to grow instead of wheat and the reason. It downloads as CSV for the growers' meeting.
- **Expert settings** (folded away): season (2018–2025), planthopper flight distance (0.25 / 0.5 / 1 km, default 0.5 km from the region test), how fields are chosen (best fields kind to soil and water, best fields for the planthopper only, or random), a same-effort comparison, and the check against a second crop map.

## Neighbours

The page answers: *what do the farmers around me see, and what does the plant-protection office say?*

- **Write to the neighbours:** a note, a question or an alert to the plant-protection office (Pflanzenschutzdienst, LTZ Augustenberg), each optionally about one field. The office itself posts a *warning to the region*.
- **Everything / Alerts:** the region's feed, newest first, with replies under each post. A post about a field links to *My field* for accounts that may open that field.
- **Inbox** (office, advisor, administrator): alerts the office has not answered yet.
- **E-mail:** the author of an alert can send it as an e-mail with the field's figures attached. Nothing is sent automatically.
- **Accounts** (administrator): every account with its role, fields and number of posts; the administrator can delete posts.

## How we know

For advisors, scientists and judges. Five tabs:

- **Words explained:** a searchable glossary, and what each weather number means.
- **Where the data comes from:** every dataset with years, resolution, use and licence.
- **How it is worked out:** the method behind the plain words, and the region test in three charts (canopy change by season and neighbour, decline by distance to a nursery, the flight-distance fit). See [[How it works|How-It-Works]].
- **Literature:** the sources cited on the cards.
- **Use of AI:** how AI tools were used to build the platform. There is no AI at runtime.

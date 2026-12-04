# Longevity evidence dataset

Open data from [Longevity Review](https://longevityfrontier.co): how strong the human evidence is for 55 longevity interventions, every completed human trial behind each grade, and what the blood tests that track the actionable markers cost to order yourself in the United States.

Everything here is the same data the site's pages are built from, exported as plain CSV so you can sort it, chart it or join it to your own.

## Files

| File | Rows | What it holds |
|---|---|---|
| [`data/interventions.csv`](data/interventions.csv) | 55 | Each intervention with its evidence grade (G1 to G7), regulatory status, how many completed human trials we reviewed, and its page |
| [`data/human-trials.csv`](data/human-trials.csv) | 354 | Completed human trials per intervention: design, population, participants, dose, duration, the trial's own primary endpoint, whether it met it, and a PubMed or registry link |
| [`data/grades.csv`](data/grades.csv) | 7 | What each grade means, from G1 (proven in people on outcomes that matter) to G7 |
| [`data/self-order-blood-test-prices.csv`](data/self-order-blood-test-prices.csv) | 17 | Listed prices for ApoB, Lp(a), HbA1c, hs-CRP, CBC plus CMP (the PhenoAge set) and vitamin D tests at US self-order labs, with the date each price was read and what it covers |

## How the grades work

A grade answers one question: what has been shown in people? Mouse lifespan data, mechanisms and biomarker shifts count for less than randomized human trials on hard outcomes. A trial's `outcome` is judged against its own primary endpoint, never a secondary one picked afterwards, and a pooled analysis of trials already listed is not counted twice. The full method is at [longevityfrontier.co/methodology](https://longevityfrontier.co/methodology), and each grade is argued on the intervention's own page, for example [rapamycin](https://longevityfrontier.co/interventions/rapamycin-sirolimus), [metformin](https://longevityfrontier.co/interventions/metformin) or [GLP-1 drugs](https://longevityfrontier.co/interventions/glp1-agonists-semaglutide-tirzepatide).

Current split: 5 interventions at G1, 13 at G2, 13 at G3, 5 at G4, 6 at G5, 4 at G6 and 5 at G7.

## The blood test prices

Prices are list prices as each seller showed them on the date in `price_read`, before any promo code. They change, so check the seller before you buy. Side by side comparisons, with what each price includes and the codes that lower it, are on these pages:

- [Self-order blood test prices compared](https://longevityfrontier.co/labs/compare)
- [ApoB blood test](https://longevityfrontier.co/labs/apob-blood-test) and [Lp(a) blood test](https://longevityfrontier.co/labs/lpa-blood-test)
- [HbA1c blood test](https://longevityfrontier.co/labs/hba1c-blood-test) and [hs-CRP blood test](https://longevityfrontier.co/labs/hs-crp-blood-test)
- [PhenoAge blood test](https://longevityfrontier.co/labs/phenoage-blood-test) (biological age from nine routine markers)
- [Biological age tests graded](https://longevityfrontier.co/labs/biological-age-tests)
- [HSA and FSA eligible blood tests](https://longevityfrontier.co/labs/hsa-fsa-blood-tests)
- [Function Health alternatives](https://longevityfrontier.co/labs/function-health-alternatives) and [InsideTracker alternatives](https://longevityfrontier.co/labs/insidetracker-alternatives)
- [Ordering blood tests without a doctor](https://longevityfrontier.co/labs/order-blood-tests-without-a-doctor)

Disclosure: Longevity Review earns a referral commission from some of the sellers listed here when a reader buys through the site's links. Which sellers and tests the site links is decided by its published evidence bar, never by commission, and the CSV lists the prices as read whether or not the seller pays us.

## Updates

The files are refreshed from the site's data when grades, trials or prices change. Trials were last reviewed on 30 November 2026; each price row carries its own read date.

## Cite

Longevity Review (2026). Longevity intervention evidence grades, completed human trials, and US self-order blood test prices [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24819271

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it for anything, including commercially, with credit to "Longevity Review (longevityfrontier.co)" and a link back.

## Corrections

If a grade, trial or price is wrong, open an issue with the source and we will fix it on the site and here.

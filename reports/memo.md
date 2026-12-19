# NYC Coffee Shop Location Shortlist

### Memo: Where to open a new coffee shop in New York

| | |
|---|---|
| **TO** | Leadership team |
| **FROM** | Michél Lipan, Data Analyst |
| **DATE** | 1 December 2026 |
| **SUBJECT** | Thirteen NYC ZIP codes pair strong coffee demand with few competitors: evaluate them on the remaining area conditions next |

<!-- memo body starts -->
## Bottom line
**Thirteen** of NYC's 177 ZIP-code areas (NYC Health Department) offer attractive market conditions to open a new coffee shop: fewer coffee shops and more customer reviews than the typical ranked ZIP. The top five balance demand and competition best.

| Rank | ZIP | Neighbourhood | Borough | Coffee shops | Median Google reviews per shop |
|---|---|---|---|---|---|
| 1 | 11218 | Kensington / Windsor Terrace | Brooklyn | 8 | 231 |
| 2 | 11221 | Bedford-Stuyvesant (East) / Bushwick | Brooklyn | 16 | 334 |
| 3 | 11375 | Forest Hills | Queens | 14 | 249 |
| 4 | 10029 | East Harlem | Manhattan | 14 | 242 |
| 5 | 10005 | Financial District | Manhattan | 9 | 197 |

All 13 shortlisted ZIPs, with their metrics, are in the dashboard and its HTML version (see Deliverables below).

## Key findings

- Competition: **Manhattan has half the city's 2,167 coffee shops.** Its busiest ZIPs have 72 to 77 competitors each.
- Demand: **Review volume follows competition density.** Manhattan's coffee shops average 524 Google reviews per shop, well ahead of the other boroughs. 
- **Best market conditions balance both:** demand and competition move together, so the shortlist ranks ZIPs where reviews per shop are high *relative* to the number of competitors. The 13 shortlisted ZIPs have above-median demand (191 reviews per shop) and below-median competition (23 shops). The top five balance the two best.
- Satisfaction: **Ratings are high everywhere.** Borough averages run from 4.4 to 4.6 stars, so ratings are context, not a ranking input.
- Health: **The first graded inspection is the hard one, but Coffee is low risk.** When matters more than where: only half of coffee shops' first graded inspections earn an A (score 13 or less). However, cuisine category risk for 'Coffee/Tea' overall is low, sitting at 5th cleanest with an A as the category norm at latest inspection (often the re-inspection), so a B would stand out.
- **Mid-priced shops get more reviews, not better ratings.** Mid-priced ($$) shops have about 70% more Google reviews than budget ($) shops, with no better ratings or scores.

## Recommendations

1. **Evaluate all 13 ZIPs on the remaining area-level market conditions:** 
    - Daytime commuter traffic (a business district like 10005 has few residents but customers commute in), 
    - transit access, 
    - commercial rent (affordability) and vacancy (availability), 
    - and target-customer fit. 

2. **Then search for sites in the ZIPs that pass:** vacant storefronts within budget, their walk to the subway, nearest competitors and passers-by at peak hours. Estimate the finalists' sales potential from comparable cafés before the lease.

3. **Budget for the first graded inspection.** Plan the fit-out and food-safety routine to earn an A first time. In 11221, where competitors average a score of 16.6, an A stands out.
4. **Match the borough's price mix.** Only Manhattan is majority mid-priced (57%); Brooklyn is 45% and Queens 33%.
<!-- memo body ends -->

## Deliverables

- Interactive dashboard: [Tableau Public](https://public.tableau.com/app/profile/michel.lipan/viz/NYCCoffeeShopLocationShortlist/CoffeeShopNYC)
- HTML version (faster to load): [GitHub Pages](https://michel-lipan.github.io/nyc-coffee-shop-location-shortlist/)
- Full analysis, findings, and limitations: [Jupyter notebook](../notebooks/nyc_coffee_shop_analysis.ipynb)

---

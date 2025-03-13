If homes are to be treated as consumer durables*, they need a way to be valued according to quality and maintenance level. 

The Fairhold calculator values the different components of a house accordingly and depreciates them linearly over the course of their useful lives. Maintenance spend is then added to each component's value to counter depreciation. The amount of maintenance spend is calculated as a percentage of the house's replacement cost, either: 
- 1.5% (low, eg the bare minimum: things are replaced when they cease to function and essential maintenance such as boiler repairs are carried out)
- 1.9% (medium, replacements are carried out before they are truly needed) 
- 2.5% (high, replacements are carried out in advance of substantial deterioration and a major improvement work such as an extension is carried out) 

_*A consumer durable is a manufactured consumer good that is expected to have a relatively long useful life (eg a car or household appliance)._

# Replacement cost

Calculated using house size and [CostModelling](https://costmodelling.com/building-costs) data on construction costs by house type.

# Depreciation

Premised on the idea that a house is made up of shearing layers, Fairhold prices homes as consumer durables in a way that takes the differing lifespans of a house's components into account.

## Shearing layers: house components

| Component | Percentage of total house value |
| -------- | ------- |
| Foundations | 21% |
| Structure and envelope | 25% |
| Cladding | 4% |
| Roofing | 4% |
| Windows | 4% |
| Internal linings | 4% |
| Bathroom fixtures | 4% |
| Fit-out | 5% |
| Kitchen units | 4% |
| Electrical appliances | 4% |
| Electrical services | 4% |
| Ventilation services | 4% |
| Water and heating services | 8% |
| Floor coverings | 2% |
| Landscaping | 3% |

## Life expectancies

We then estimated typical life expectancies per-component, mainly using figures from [eTool's Typical Life Expectancy of Building Components](https://etoolglobal.com/wp-content/uploads/2015/10/BuildingComponentLifeExpectancy.pdf), as well as from [Wholesale Bathrooms](https://wholesale-bathrooms.co.uk/how-long-should-a-new-bathroom-last/), [Modobath](https://www.modobath.com/inspiration/understanding-the-expected-lifespan-of-bathroom-fixtures/), [RepairAid](https://www.repairaid.co.uk/life-expectancy-appliances/), [Envirotec](https://www.envirotec.co.uk/blog/what-is-the-lifespan-of-an-air-handling-unit/) and [AMS](https://ams.limited/how-long-should-an-hvac-system-last/).

| Component | Typical expectancy |
| -------- | ------- |
| Foundations | 110 |
| Structure and envelope | 65 |
| Cladding | 40 |
| Roofing | 42 |
| Windows | 43 |
| Internal linings | 31 |
| Bathroom fixtures | 20 |
| Fit-out | 24 |
| Kitchen units | 18 |
| Electrical appliances | 12 |
| Electrical services | 20 |
| Ventilation services | 15 |
| Water and heating services | 28 |
| Floor coverings | 26 |
| Landscaping | 39 |

## Per-component depreciation

Assuming that each component depreciates linearly over its estimated lifespan, each component is written down by a steady percentage of the _original component cost_.

The calculator also assumes that, so long as other components (eg cladding, roofing, etc.) are maintained, these protect the foundations, structure and envelope. Thus, when houses are maintained, their foundations, structor and envelope do not depreciate. In the 'No maintenance' model, these components _do_ depreciate.

| Component | Yearly depreciation (with maintenance) | Yearly depreciation (without maintenance) |
| -------- | ------- | ------- | 
| Foundations | 0.0% | 0.91% |
| Structure and envelope | 0.0% |  1.54% |
| Cladding | 2.49% | 2.49% | 
| Roofing | 2.37% | 2.37% |
| Windows | 2.30% | 2.30% |
| Internal linings | 3.20% | 3.20% |
| Bathroom fixtures | 5.00% | 5.00% |
| Fit-out | 4.17% | 4.17% |
| Kitchen units | 5.56% | 5.56% |
| Electrical appliances | 8.33% | 8.33% |
| Electrical services | 4.93% | 4.93% |
| Ventilation services | 6.67% | 6.67% |
| Water and heating services | 3.57% | 3.57% |
| Floor coverings | 3.90% | 3.90% |
| Landscaping | 3.43% | 3.43% |

# Maintenance

Various rules of thumb suggest that homeowners may typically spends from [1%](https://www.checkatrade.com/blog/cost-guides/house-maintenance-cost/) up to [4%](https://www.bastionbuildersbedford.co.uk/blog/what-is-the-average-maintenance-cost-of-a-house-in-the-uk-2024/#:~:text=Watch%20on,annual%20upkeep%20costs%20on%20average.) of a house's market value on maintenance per year. But the same house placed in London or the northeast would be valued very differently, and the difference in labour costs would not account for the difference in maintenance values should a 2% rule of thumb be followed. 

To estimate a reasonable percentage of a house's replacement value instead, we started by gathering approximate costs of major works to each component. 

| Component | Cost of work | Source |
| -------- | ------- | ------- | 
| Foundations | n/a | n/a |
| Structure and envelope | £6,000 | [HomeOwners Alliance](https://hoa.org.uk/advice/guides-for-homeowners/i-am-buying/house-renovation-costs/) estimated cost of treating subsidence, 2024 |
| Cladding | £8,000 | [Check-A-Trade](https://www.checkatrade.com/blog/cost-guides/house-cladding-cost/), 2023 | 
| Roofing | £7,000 | References [NewBrix](https://www.newbrix.co.uk/blog/how-much-you-typically-spend-on-a-new-home-in-the-first-year.html) and [HOA](https://hoa.org.uk/advice/guides-for-homeowners/i-am-buying/house-renovation-costs/) |
| Windows | £3,482 | [NewBrix](https://www.newbrix.co.uk/blog/how-much-you-typically-spend-on-a-new-home-in-the-first-year.html) and [HOA](https://hoa.org.uk/advice/guides-for-homeowners/i-am-buying/house-renovation-costs/), pre-2020 |
| Internal linings | £4,050 | [Check-A-Trade](https://www.checkatrade.com/blog/cost-guides/cost-put-up-drywall/), 2022 |
| Bathroom fixtures | £6,000 | [HomeOwners Alliance](https://hoa.org.uk/advice/guides-for-homeowners/i-am-buying/house-renovation-costs/), 2024 |
| Fit-out | £6,000 | [NewBrix](https://www.newbrix.co.uk/blog/how-much-you-typically-spend-on-a-new-home-in-the-first-year.html) and [HOA](https://hoa.org.uk/advice/guides-for-homeowners/i-am-buying/house-renovation-costs/), pre-2020 |
| Kitchen units | £10,000 | [HomeOwners Alliance](https://hoa.org.uk/advice/guides-for-homeowners/i-am-buying/house-renovation-costs/), 2024 |
| Electrical appliances | £2,000 | [Check-A-Trade](https://www.checkatrade.com/blog/cost-guides/new-kitchen-cost/) (kitchen appliances), 2024 |
| Electrical services | £5,650 | [Check-A-Trade](https://www.checkatrade.com/blog/cost-guides/rewire-house-cost/) (3-bed flat), 2023 |
| Ventilation services | £6,450 | [Check-A-Trade](https://www.checkatrade.com/blog/cost-guides/mvhr-cost/) (average MVHR), 2022 |
| Water and heating services | £2,805 | [NewBrix](https://www.newbrix.co.uk/blog/how-much-you-typically-spend-on-a-new-home-in-the-first-year.html) and [HOA](https://hoa.org.uk/advice/guides-for-homeowners/i-am-buying/house-renovation-costs/), pre-2020 |
| Floor coverings | £1,531 | [NewBrix](https://www.newbrix.co.uk/blog/how-much-you-typically-spend-on-a-new-home-in-the-first-year.html) and [HOA](https://hoa.org.uk/advice/guides-for-homeowners/i-am-buying/house-renovation-costs/), pre-2020 and [Check-A-Trade](https://www.checkatrade.com/blog/cost-guides/wooden-flooring-cost/) (average for wood flooring), 2023 |
| Landscaping | £1,000 | [Check-A-Trade](https://www.checkatrade.com/blog/cost-guides/garden-landscaping-cost/) (ballpark for terrace and garden levelling), 2024 |

We then estimated various frequencies per work per maintenance level, averaged the costs out to a yearly figure and then derived percentages of house replacement value from them. This is how we arrived at our 1.5%, 1.9% and 2.5% maintenance level costs. 

# House cost over time

The factors above all contribute to how a house is valued over time. 

1. **Replacement cost**: The full replacement cost of an equivalent newly built house is used as the starting value.
2. **Depreciation**: Each component depreciates at different rates as outlined above, with some components losing value faster than others. 
3. **Maintenance**: Regular maintenance counteracts depreciation. 
4. **Improvements**: This falls into the maintenance category but is more applicable to the 'high' spender; it includes major works such as adding an extension. 

Under Fairhold, a house's value may be predictable as it treats the home as a collection of physical assets with known depreciation schedules.

## Value profiles by maintenance level
### No maintenance

- Experiences the steepest decline in value
- All components, including foundations and structure, depreciate linearly

### Low Maintenance (1.5%)

- Foundations and structure are preserved
- Essential components are replaced only when they fail

### Medium Maintenance (1.9%)

- Proactive replacement before complete failure
- More regular preventative maintenance

### High Maintenance (2.5%)

- Components replaced well before end of life
- Includes improvements and upgrades

This approach to valuation creates a more transparent connection between housing costs and physical asset value, separate from land speculation, making housing more affordable while encouraging proper home maintenance.
Kuwait uses nearly 40 times as much fresh water as nature gives it each year. The gap comes from old groundwater that rain does not replace. Water made from the sea is not even counted. This dataset shows how much fresh water each country takes, how much goes to farms, and how that compares with what nature puts back. It covers 181 countries and territories from 1962 to 2022.

## What stands out

- **Sixteen countries take so much that they eat into the water their rivers need, or into old groundwater.** Most are in the Middle East and North Africa, but Pakistan, Uzbekistan and Turkmenistan are there too.
- **India takes the most,** about 650 billion cubic metres a year. That is nearly half as much again as the United States.
- **Farms drink most of it.** Seven tenths of the world's withdrawals go to crops and livestock. In Pakistan it is 94%, in Britain 14%.
- **Rich countries have cut back.** By 2015 the United States was taking 14% less than in 1980. Germany takes about half what it took in 1992.

## Data

- `data/water-use.csv`: one row per country and year.
- `data/water-use-regions.csv`: the same for the world, its regions and groups such as high-income countries. The groups overlap, so don't add them up.

## Caveats

- **Many "2022" figures are older.** The source repeats a country's last number until a new one comes in. India's has not moved since 2010, or Vietnam's since 2005. The column `withdrawal_unchanged_since` shows where this happens.
- **So a flat line is not a steady country.** It usually means nobody has sent a new count. Smooth slopes between two counts are often filled in too.
- **Withdrawn does not mean used up.** Water that cools a power station mostly goes back to the river.
- **World totals start in 2014,** and early years cover few countries.

## Source and licence

World Bank, World Development Indicators, series [ER.H2O.FWTL.K3](https://data.worldbank.org/indicator/ER.H2O.FWTL.K3), [ER.H2O.FWAG.ZS](https://data.worldbank.org/indicator/ER.H2O.FWAG.ZS), [ER.H2O.FWST.ZS](https://data.worldbank.org/indicator/ER.H2O.FWST.ZS), from AQUASTAT, the water database of the UN Food and Agriculture Organization. Licence: [Creative Commons Attribution 4.0](https://datacatalog.worldbank.org/public-licenses#cc-by). We put the series side by side, added the column that marks repeated figures, and split countries from groups. The World Bank does not endorse this copy.

See also [population by country](https://datahub.io/core/population).

## Upkeep

Updated monthly: a job asks the World Bank for new figures and stops if the licence changes or countries go missing. New years arrive a few years late. Figures quoted here are those listed for 2022 unless they say otherwise.

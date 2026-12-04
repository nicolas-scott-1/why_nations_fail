# Evaluating the hypothesis in "Why nations fail"

Author: Nicolas Scott\
Year: 2026

## Abstract

A simple validation model to check, as postulated by the authors of "Why Nations Fail", if the inclusiveness of institutions where really the main driver of economic prosperity. I used the index of democracy as a proxy for the inclusiveness of institutions and the GDP per capita as a measure of the economic success. I found that the relation between both metrics was strong and that a simple exponential function could fit the data with a high coefficient of determination.

## Introduction

In the essay "Why Nations Fail", the authors explains why inclusive (democratic) institutions are the main drivers of a country properity. While many economists must have done this kind of research before, I wanted to try to validate this hypothesis myself. So I looked for proxies for the inclusiveness of institutions and the prosperity of each nations and checked to see if I cound make a simple model able to valide the book's hypothesis.

## Methodologie

As a proxy for the inclusiveness of institutions, I used the index of democracy for the year 2024. Some other various income inequality measures are also included to look for the best indicator:
- Gini coefficient from the World Institute for Development Economics Research
- Pre-tax national income Top 10% share from the World Bank group
- Income decile 1 group share of resources from the World Institute for Development Economics Research
- Income decile 1 group share of resources from the Poverty and Inequality Platform (WBG)

The data was extracted from the wikipedia page [The Economist Democracy Index](https://en.wikipedia.org/wiki/The_Economist_Democracy_Index).

As a proxy for the level of prosperity, I used the GDP per capita, CIA data (2023 or 2024). The data was extracted from the wikipedia page [List of countries by GDP (PPP) per capita](https://en.wikipedia.org/wiki/List_of_countries_by_GDP_(PPP)_per_capita) and the wikipedia page [List of countries by income inequality](https://en.wikipedia.org/wiki/List_of_countries_by_income_inequality).

Only countries where both the GDP and the index of democracy where available where kept for the final data set. Also, along with the GDP per capita, the list of countries with distorted GDP was used to spot outliers. This list includes countries with high oil and gas exports, countries that are tax havens and countries with effective society. The list of oil and gas exported was expended with a more comprehensive list, as found in the wikipedia page [List of countries by oil exports](https://en.wikipedia.org/wiki/List_of_countries_by_oil_exports).

## Results

By doing a correlation matrix between our metrics ([Figure 1](#figure-1)), we were able to verify the right proxies to use. The GDP and alternate GPD from the economic data where so close (99% Pearson correlation) that we could use either, but the GDP got slighly better correlations with our institution inclusiveness proxies:
- 57% for the democracy index while alternate GDP had 55% correlation;
- 30% for the Gini coefficient while alternate GDP had 29% correlation;
- 14% for the Income Decile (Poverty and Inequality Platform) while alternate GDP had 13% correlation.

So as the proxy for a country prosperity, the GDP per capita was used.

Selecting the institution inclusiveness factor was obvious as the democracy index was much better correlated with the GDP then any of the other selected proxies, with a Pearson correlation of 57%. We can also see that the other inclusiveness metrics (Gini coefficient, both Income Decile ratings and the World Inequality Database score) are all clustered together, with correlation (positive and negative) ranging from 58% to 78%. Only the World Institute for Development Economics Research Income Decile and the World Inequality Database score are decoupled with a correlation of only 19% (negative). The democracy index get correletions with these four metrics that are ranging from 2% to 43% (all negative). This tell us that they do not measure the same king of inclusiveness and do not fit well with our hypothesis.

### Figure 1
![Figure 1: Correlation matrix for the GDP and alternate GDP, along with the various metrics for institution inclusiveness (democracy index, Gini coefficient, both income decile and the World Inquality Database.)](/images/correlation_plot.png)
**Figure 1**: Correlation matrix for the GDP and alternate GDP, along with the various metrics for institution inclusiveness (democracy index, Gini coefficient, both income decile and the World Inquality Database.

Once the GDP per capita and the democracy index where confirmed as our proxies to validate the hypothesis, the distribution of all 153 countries with the required data were visualized ([Figure 2](#figure-2)). We can see that most countries lie along a growth curve, but a lot of outliers are sitting outside that curve. By coloring countries with distorded GDP, we can see that oil and gas explain must of the outliers, when the democracy index is low. But when the democracy is stable, natural ressources do not skew the GDP that much. The same can't be said about tax havens. The sample is too small but they seem to skew the income whatever the democracy index.

Some other not tagged outliers include:
- Bahrain, a known oil producer country that is not at the top of the list used (Bahrain has a population of only 1.5 millions inhabitants in the 2020 census, so its oil production, while not at the top, can easily alter the GDP per capita);
- Turkey and Belarus, that had a drastic reduction of their democracy index in the last 20 years that may not have time yet to impact their income;
- The USA, that also took a drop in the democracy index and is an oil producer;
- Guyana, which seems to be an unlisted tax haven.

The sample for effective society is very small and these countries are all high democracy and high GDP, so they do not skew the results. Which may be because low corporate taxes and protection are only effective and safe in high income countries with strong rules of law.

To clean the data from outliers to fit a curve, we will the following all data points that are over the grey dashed line that are:
- Tax havens
- Oil & Gas producers

The justification is that these countries have really skewed incomes relative to their population. The other tax havens or ressource producers must not trade enough relative to their population and do not need to be isolated. Also, without more evidence, countries without any official explanation for their high incomes, like Turkey, should not be eliminaterd just because they do not fit with the rest of the data.

### Figure 2
![Figure 2: All 153 countries with regular countries in blue, oil & gas exporters in black, tax havens in red and efective societies in green. Above the dashed line, countries with distorded GDP are considered as outliers and shown faded out.](/images/cleaned_democracy_gdp_plot.png)
**Figure 2**: All 153 countries with regular countries in blue, oil & gas exporters in black, tax havens in red and efective societies in green. Above the dashed line, countries with distorded GDP are considered as outliers and shown faded out.

As we have of typical growth looking curve, an exponential function was fitted on the data. This correspond to the following equation (equation 1):

$`y = \alpha + e^{\beta x} \kern{1in} \text{(Equation 1)}`$

Where:
- $`x`$ is the democracy index
- $`y`$ is the GDP per capita
- $`\alpha \text{ and } \beta`$ are constants to be determined

The resulting model ([Figure 3](#figure-3)) has a coefficient of determination ($`R^2`$) of 0.652 and an adjusted ($`R^2`$) of 0.647. The root mean squared error (RMSE) is 12450.

### Figure 3
![Figure 3: The exponential curve fitted to the data with the 95% confidence interval.](/images/fitted_democracy_gdp_plot.png)
**Figure 3**: The exponential curve fitted to the data with the 95% confidence interval (orange area around the curve).

## Conclusion

We have a really good fit using an exponential function. The coefficient of determination tell us that our model, based solely on the democracy index to predict the GDP per capita, explains nearly two thirds of the variance in the data.

There's a lot of other factors that can contribute to the prosperity of a country. The geographic lay of the land, the trade oppertunities, the abundance of natural resources, the recent poltical history and conflict with neighbors. But the fact that the democracy index is so closely linked to the GDP per capita is revealing. We can conclude that the hypothesis that the prosperity of a nation lies mainly with its institution and that for high prosperity inclusive institutions are needed.

Still, the fact that the model is an exponential function means that for high democracy index countries (index over 5) the influence of the inclusive institutions is prevalent. But for low democracy index countries (index of 5 or less), predicting with accuracy the GDP is difficult as the variance from the background noise is greater than the contribution from the democracy index alone. For these countries the GDP cluster just above the baseline (the $`\alpha`$ constant in the exponential function). This means that the effect of inclusive institution on prosperity is only meaningfull once past a certain threshold of inclusiveness.

## Bibliography

James Robinson and Daron Acemoglu. *Why Nations Fail: The Origins of Power, Prosperity, and Poverty.* Random House, 2012. http://www.randomhouse.com.

# The Finance and Economics Papers Podcast: Consumers Know Something. Lettau and Ludvigson (2001) on the Consumption-Wealth Ratio and Stock Returns

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Lettau, M., & Ludvigson, S. (2001). Consumption, aggregate wealth, and expected stock returns. *The Journal of Finance*, 56(3), 815-849.
- **Read the paper:** https://doi.org/10.1111/0022-1082.00347
- **Topics:** Asset pricing; return predictability; consumption-based asset pricing; cointegration; macro-finance; out-of-sample forecasting
- **Length:** 27 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, a paper that found a stock market forecaster hiding in the national accounts. Martin Lettau and Sydney Ludvigson, "Consumption, aggregate wealth, and expected stock returns," Journal of Finance, 2001. Thirty pages, three macro series everyone has, and one variable with a name you'll be saying all week: cay.

MIGUEL: Cay. Like the key to the market?

MEI: Spelled c, a, y. Consumption, assets, labor income. Here's the hook. By 2001 everyone agreed stock returns were somewhat predictable, but the predictors that worked, like the dividend yield, needed horizons of several years. Over a business cycle almost nothing worked, and macro variables had been, in the authors' words, "especially dismal." Then this paper built one macro variable that beats the dividend yield at one to five quarters. One standard deviation above normal, and expected real returns next quarter are about 220 basis points higher. Roughly nine percent a year.

MIGUEL: Nine percent from consumption data. Go on.

MEI: The authors. Both were economists in the Research Department of the Federal Reserve Bank of New York when they wrote it. Martin Lettau did his PhD at Princeton, went from the New York Fed to NYU Stern, and since 2008 holds the Kruttschnitt Family Chair in Financial Institutions at Berkeley Haas.

MIGUEL: And Ludvigson?

MEI: Sydney Ludvigson, also a Princeton PhD, in 1996, joined NYU in 2001 and is today the Julius Silver, Roslyn S. Silver and Enid Silver Winslow Professor of Economics there. According to RePEc, her doctoral advisor was John Campbell, who is the second name thanked in this paper, and whose log-linear tricks are all over its first section.

MIGUEL: The student forecasts the market, the advisor gets a footnote. Academia.

MEI: Two details from the paper. It was presented at the NBER Asset Pricing meeting in May 1999, and the editor who handled it was Rick Green, later president of the American Finance Association. And footnote seven gives the web addresses on the New York Fed's site where the authors posted the data, so anyone could download cay. Let's start with the problem.

## The problem

MEI: Start with what was known in 2001. Expected excess returns on stocks seem to move with the business cycle. The evidence came from financial ratios: price to dividends, price to earnings, dividends to earnings. High prices relative to fundamentals predicted low returns. But that power showed up mostly at horizons of two years and beyond. Over the length of a business cycle, returns looked only weakly forecastable.

MIGUEL: And macro variables?

MEI: Dismal, their word. Consumption growth, income growth, none of them forecast returns. And that's awkward, because there are two stories for why returns are predictable at all. One is that markets are inefficient. The other is that predictability is the rational response to time-varying investment opportunities, say because risk aversion rises in recessions, as in Sundaresan 1989, Constantinides 1990 and Campbell and Cochrane 1999. If the rational story is right, then macro variables should forecast returns. The business cycle is a macro phenomenon.

MIGUEL: So the theory says macro should work and the data said macro doesn't. Translate the fix, please.

MEI: The fix is to stop looking at growth rates and look at a level relationship. Consumption, asset wealth and labor income share a long-run trend. In the short run they drift apart. The paper's claim is that those temporary gaps, the deviations from the shared trend, forecast stock returns. Even though the growth rates of the same three series don't.

MIGUEL: Why would a gap know something the growth rates don't?

MEI: Think of a thermostat. The temperature of the room this minute tells you little about what the heating will do next. The gap between the room and the setting tells you everything. Growth rates are the temperature. The deviation from trend is the gap, and it's the gap that the system acts on.

MIGUEL: And the setting here is where consumption normally sits relative to wealth and income.

MEI: Right. Now here's the intuition for why the gap is informative, and it's the heart of the paper. Picture an investor who wants a smooth consumption path. Suppose she expects stock returns to be high next year. She's richer in expectation, so she consumes a bit more today out of her current wealth and income. Consumption rises above its usual relationship with wealth and income. Now suppose she expects returns to be low. She tightens up today, and consumption dips below trend. So the gap between consumption and wealth is a readout of what consumers expect returns to be.

MIGUEL: Consumers as a giant forecasting committee that doesn't know it's voting.

MEI: Exactly. Their own optimizing behaviour leaks their expectations into the national accounts. And the beautiful part is that this doesn't depend on a particular model of preferences. It falls out of the budget constraint.

## The setup: deriving cay

MEI: Let's derive it, with words instead of symbols. Take a representative agent whose total wealth, W, is human capital plus asset holdings. Each period she consumes C, and what's left earns the return on total wealth. That's equation one: next period's wealth is this period's wealth minus consumption, times one plus the return.

MIGUEL: The budget constraint everyone writes on day one.

MEI: Right. Now Campbell and Mankiw in 1989 showed that if the consumption-wealth ratio is stationary, meaning it wanders but always comes back, you can take logs and a first-order Taylor expansion and get something linear. Solve it forward, and the log consumption-wealth ratio equals a discounted sum of all future returns on wealth, minus a discounted sum of all future consumption growth. The discount factor is the steady-state ratio of saving to wealth.

MIGUEL: So the ratio today is a weighted average of the whole future.

MEI: And it holds ex post as an identity, which means it also holds in expectation. That's equation four, and it has a sharp implication. If the consumption-wealth ratio ever moves, then either future returns or future consumption growth must be predictable. There is no third option.

MIGUEL: Let me restate that. If I'm consuming a big fraction of my wealth today, it's either because I expect my wealth to earn a lot, so I can afford it, or because I expect to cut back later. Those are the only two ways the books balance.

MEI: Perfectly put. And notice what the paper does not need. It doesn't need a utility function, a risk aversion number, or a specific model of how returns are set. Different models change what agents condition on, but every one of them delivers this equation, because it's accounting.

MIGUEL: Okay, but I can't observe total wealth. Nobody knows the market value of human capital.

MEI: That's obstacle number one, and here's the paper's trick to get around it. Assume the nonstationary part of human capital, the part that trends, is captured by labor income. Log human capital equals log labor income plus a constant plus something stationary. They give three justifications. Labor income as the annuity value of human wealth. A Gordon growth model where expected returns on human capital are constant. Or labor income as the dividend on human capital, as in Campbell 1996 and Jagannathan and Wang 1996. In every version, labor income carries the trend.

MIGUEL: So human capital is the house and labor income is the rent. If I know the rent, I know roughly what the house is worth.

MEI: That's the Gordon version, yes. Next, write log total wealth as a weighted average of log asset wealth and log human capital, with weight omega, the average share of assets in total wealth. Do the same for returns. Substitute everything into equation four, and you get equation nine. On the left: log consumption, minus omega times log assets, minus one minus omega times log labor income. That's cay. On the right: a discounted sum of expected future asset returns, expected human capital returns, and expected consumption growth, all stationary.

MIGUEL: So cay equals expected future stuff.

MEI: And because the right side is stationary, the left side must be too. Which means consumption, assets and labor income are cointegrated. Two definitions. A series has a unit root when shocks to it never fade, like a random walk. Two or more such series are cointegrated when some fixed combination of them is stationary: they can wander, but they can't wander away from each other. cay is that combination. It's the deviation from the shared trend.

MIGUEL: And it'll forecast asset returns if what?

MEI: If expected returns on human capital and expected consumption growth aren't too volatile, or move together with expected asset returns. Then the asset return term dominates and cay is a proxy for expected returns on the market.

MIGUEL: This feels familiar. Isn't this just the dividend yield story?

MEI: Very good. Campbell and Shiller in 1988 showed that the log dividend-price ratio equals a discounted sum of expected returns minus expected dividend growth. Same shape. In the consumption version, consumption plays the role of the dividend. The authors say it directly: consumption is the dividend paid from aggregate wealth. In an exchange economy with no labor income, the two ratios are the same thing rescaled. With labor income, they come apart, and cay has a theory of consumption behind it that dividends don't.

## The mechanics: estimating the trend

MEI: Obstacle number two. Omega, the weight, is unknown, so the trend has to be estimated. Normally regressing consumption on assets and income would be hopeless, because everything is endogenous. But cointegration rescues you. Ordinary least squares estimates of a cointegrating vector are superconsistent: they converge at a rate proportional to the sample size T, instead of the square root of T. Endogeneity doesn't bias them.

MIGUEL: Superconsistent. That sounds like a superhero whose power is paperwork.

MEI: It is a very useful superhero. It also means that when you later use the estimated cay as a regressor, you don't need to correct the standard errors for the fact that it was generated.

MIGUEL: Generated regressor. Remind me why that's normally a problem.

MEI: Normally, if you estimate a variable in step one and use it in step two, the step-one estimation error leaks into step two and your standard errors are too small. Here the step-one error shrinks so fast, at rate T, that by the time you get to step two it's negligible. Data: quarterly, per capita, in 1992 dollars, from the fourth quarter of 1952 to the third quarter of 1998. Consumption is nondurables and services, excluding shoes and clothing, with the usual assumption that total consumption is a constant multiple of that, here a multiple in logs. Asset wealth is the Fed's household net worth series. Labor income is wages, salaries, transfers and other labor income, after taxes and social insurance contributions.

MIGUEL: And they check the unit roots.

MEI: Each series has one, and the appendix runs Phillips-Ouliaris and Johansen tests. The Johansen L-max statistic rejects no cointegration at every lag length and can't reject exactly one cointegrating vector. One shared trend, as the theory says. Then they estimate it with dynamic least squares, from Stock and Watson 1993: regress consumption on assets and income plus eight leads and lags of their first differences, which mops up the endogeneity.

MIGUEL: Leads? You use future changes in wealth to estimate today's trend?

MEI: Only the changes, and only to clean up the error term. The trend coefficients come from the levels, and the leads and lags are thrown away afterwards. Footnote eight says the estimates barely move for any number of leads and lags from one to eight, and Johansen's maximum likelihood gives similar numbers. Equation twelve: consumption equals 0.61 plus 0.31 times assets plus 0.59 times labor income, with t-statistics of about 8, 12 and 24.

MIGUEL: Those two coefficients don't add to one.

MEI: They add to 0.90, and that pins down the scaling constant lambda at about 1.10. Rescale, and the share of assets in total wealth is close to one third, human capital close to two thirds. Which is what a Cobb-Douglas economy with a capital share of 0.34 would give you, the number real business cycle people have used since Kydland and Prescott. A nice sanity check from a completely different literature.

MIGUEL: So the data just handed them the labor share.

MEI: Now the first real test, Table I. If cay is a deviation from trend, something has to adjust to close the gap. Which of the three? They run a cointegrated VAR: the growth of each series on two lags of all three growth rates and the lagged cay. The coefficient on lagged cay in the asset growth equation is 0.445, with a t-statistic of 3.5. In the consumption equation it's minus 0.015. In the labor income equation 0.10, insignificant.

MIGUEL: So when consumption is high relative to wealth, it's wealth that moves to catch up.

MEI: Wealth adjusts. Consumption and income don't. The deviation is best described as transitory movement in asset wealth. And assets move because returns move. So the next question is whether cay forecasts returns.

## The numbers: one quarter ahead

MEI: Table II first, the summary statistics. cay's first-order autocorrelation is 0.79. The dividend yield's is 0.93. That matters because very persistent regressors cause the inference problems Stambaugh and others warned about. cay is persistent, but much less so. Its contemporaneous correlation with excess returns is 0.28.

MIGUEL: And the picture?

MEI: Figure 1 plots cay against excess returns on the S&P, both standardized, with recessions shaded. cay rose in the 1950s before a run of good returns, fell before the bear markets of the 1970s, and turned negative before the 1987 crash. It tends to rise in recessions and fall in booms. And then there's the end of the sample. cay went negative in 1995 and fell sharply until mid 1998, while the market kept climbing. The authors call the current readings "foreboding" for returns in 2000 and beyond.

MIGUEL: Written around 2000, published June 2001. I know how that story ends.

MEI: They were careful to say a structural shift couldn't be ruled out. Now Table III, the benchmark regressions. One-quarter-ahead returns on the S&P and the CRSP value-weighted index, with Newey-West standard errors. Lagged return alone: R-squared of one percent for real returns, zero for excess returns. Add last quarter's cay: adjusted R-squared of nine percent, for both. Coefficient about 2.2, t-statistic above 3.

MIGUEL: Nine percent of next quarter's return. That's a lot for one quarter.

MEI: For quarterly returns it's remarkable. And the units: cay has a standard deviation of about 0.01, so 2.2 times 0.01 is 220 basis points per quarter, roughly nine percent annualized. With the broader CRSP index the R-squared is ten percent and the t-statistic goes above four. Which makes sense: the theory is about the market portfolio, and CRSP is the broader proxy.

MIGUEL: And the usual suspects?

MEI: Panel C throws them in. Dividend yield alone, one quarter ahead: R-squared zero. Dividend yield plus the payout ratio, Lamont's variable: two percent. Add cay: nine percent, and cay is the only significant one. Then the kitchen sink: dividend yield, payout ratio, relative bill rate, term spread, default spread and cay. Only two matter, cay and the relative bill rate, which is the T-bill rate minus its twelve-month moving average. Across every specification, cay's coefficient stays between 1.9 and 2.3 and its t-statistic above 3.

MIGUEL: So it isn't proxying for something they already had.

MEI: It carries new information. And notice one thing in Panels A and B. cay forecasts excess returns over the Treasury bill just as well as it forecasts real returns, nearly the same coefficient, the same R-squared. So this is about the risk premium moving, and the authors lean on that in the conclusion: it's direct evidence that risk premia vary at business cycle frequencies, where the dividend yield could only hint at it from long horizons.

MIGUEL: Because if it were just interest rates moving, the excess return regression would go flat.

MEI: Exactly. One more fact: cay is countercyclical. Its correlation with consumption growth is minus 0.07 and with GDP growth minus 0.12. In booms consumption rises, but assets rise faster, so cay falls. That's exactly what Campbell and Cochrane's habit model predicts: in booms consumption climbs above habit, risk aversion falls, risk premia fall, and the ratio of consumption to wealth falls.

MIGUEL: Practical question. Macro data come out late.

MEI: About a month after the quarter. Footnote ten: use cay lagged two quarters instead of one, and it still works, with a coefficient of about 1.6 and five extra points of R-squared.

## Out of sample

MEI: Now the objection every referee would raise. The coefficients inside cay, the 0.31 and 0.59, were estimated on the full sample. So cay in 1960 secretly knows something about 1998. That's look-ahead bias.

MIGUEL: Guilty until proven innocent.

MEI: So Section V re-estimates everything recursively. Start with data from 1952 to the first quarter of 1968, estimate the cointegrating vector and the forecasting equation, forecast one quarter ahead, add a quarter, repeat until 1998. They also report a version with the cointegrating vector fixed at its full-sample values, arguing that the theory motivates those parameters and they can be treated as known once you have enough data.

MIGUEL: And the benchmark?

MEI: Two. An autoregressive model with just the lagged return, which beats every combination of the other predictors out of sample, and a constant expected return. These are nested comparisons: the cay model contains the benchmark as a special case, so the question is whether adding cay helps.

MIGUEL: And "encompassing" means?

MEI: A model encompasses a rival when the rival's forecasts contain nothing useful beyond its own. The null here is that the benchmark encompasses the cay model. Rejecting it means cay has information the benchmark lacks. Table IV: the ratio of mean squared forecast errors, cay model over benchmark, is below one in every row. Between 0.975 and 0.996 when the vector is re-estimated, and between 0.92 and 0.96 when it's fixed. Then two formal tests from Clark and McCracken, an encompassing test and an out-of-sample F test, with asymptotic critical values and 10,000 bootstrap draws under the null of no predictability. Significant at the one percent level in almost every case.

MIGUEL: Almost?

MEI: One exception: cay lagged two quarters and re-estimated every period. The MSE-F test doesn't reject there, though the error is still lower. The authors note that case handicaps the theory twice over.

MIGUEL: And head to head against the dividend yield?

MEI: Table V, non-nested comparisons. cay alone against the lagged return, the dividend yield, the payout ratio and the relative bill rate, each alone. cay's error ratio is 0.96 to 0.99 with re-estimation and 0.90 to 0.93 with the fixed vector. A modified Diebold-Mariano encompassing test says the competitors don't encompass cay, at the one percent level. That's a sharp contrast with Bossaerts and Hillion, and Goyal and Welch, who had just shown that the dividend yield has no out-of-sample power at all.

## Long horizons

MEI: Section VI asks the dividend yield's favourite question: what about long horizons? Table VI, Panel A first. Does cay forecast consumption growth over one to 24 quarters? No. R-squared essentially zero everywhere.

MIGUEL: Which matters because of equation four.

MEI: Exactly. The ratio moves, it doesn't forecast consumption growth, so it must forecast returns. Same logic as dividend yields failing to forecast dividend growth. Panel B: excess returns. cay's coefficient goes from 2.16 at one quarter to 6.72 at four and 8.35 at eight. The R-squared climbs from 0.09 at one quarter to 0.18 at four quarters, and the paper mentions 0.21 at five. Hump-shaped, peaking around a year.

MIGUEL: And the dividend yield?

MEI: Insignificant at every horizon until 24 quarters, where it gets an R-squared of 0.25, and 0.39 with the payout ratio. So they split the field. cay owns horizons up to about a year, the dividend yield owns six years. Put all four variables together and the R-squared is 0.23 at four quarters and 0.42 at 24. At the four-quarter horizon, cay alone gets almost all of what the four variables get together.

MIGUEL: So the recipe is cay for next year and the dividend yield for the next decade.

MEI: That's how the authors read it. Combine them and, in their words, stock returns show substantial forecastability at horizons ranging from short to long. Before this paper, the short end of that range was empty.

MIGUEL: Why do they live at different horizons?

MEI: Two reasons. The discount factor in the cay equation is about 0.97 a quarter, versus 0.99 in the dividend-price equation, so cay discounts the far future more heavily. And cay is less persistent, which it would be if expected returns on human capital are less persistent than expected returns on stocks. Table VII redoes it all with a VAR, to avoid the small-sample bias of long-horizon regressions: the implied R-squared at four quarters goes from 0.17 without cay to 0.30 with it.

## Limits

MEI: What the authors concede. The late 1990s. Consumption sat far below trend while prices kept rising, and the tight one-quarter link weakened. They say their results don't imply forecastability in every episode. They also lean on the human capital assumption, that labor income tracks its trend. And they use aggregate data, when only a fraction of households own stocks, which they argue biases against finding anything.

MIGUEL: Did the late 1990s make them doubt the whole thing?

MEI: No, and their reasoning is neat. Some people read the bubble years as proof that returns would never be forecastable again. The authors reply that such a future would require one of two things: a constant consumption-wealth ratio, or consumption growth that is forecastable by the ratio. Neither had ever been true in the data. So by their own identity, predictability had to come back somewhere.

MIGUEL: And after 2001?

MEI: The look-ahead issue never went away. Welch and Goyal, in a 2008 Review of Financial Studies paper, put cay in a line-up with a long list of predictors and reported that most of them, cay included, had predicted poorly out of sample for thirty years. Whether cay can be built in real time is still raised whenever it appears in a regression.

MIGUEL: And the policy line at the end?

MEI: A nice one for 2001. If households smooth transitory wealth, then a stock market crash need not crush consumption, because consumption had already factored in lower expected returns. Big swings in financial wealth need not mean big swings in spending. They also point to their companion paper, "Resurrecting the (C)CAPM," which uses cay as a conditioning variable to explain the cross section of returns.

## Wrap-up: the recap

MIGUEL: Recap. The question?

MEI: Does a macro variable forecast stock returns at business cycle horizons, and why should the aggregate consumption-wealth ratio be that variable?

MIGUEL: Method?

MEI: Log-linearize the budget constraint so the consumption-wealth ratio equals discounted expected returns minus consumption growth. Replace unobservable human capital with labor income, which makes consumption, assets and income cointegrated. Estimate the shared trend by dynamic least squares on quarterly US data, 1952 to 1998, call the deviation cay, and run forecasting regressions in sample, out of sample with recursive re-estimation, and over horizons up to 24 quarters.

MIGUEL: Main takeaways?

MEI: One: cay predicts asset wealth, not consumption or income, so it's a transitory wealth signal. Two: one lag of cay explains nine percent of next quarter's excess return, ten percent for the broad CRSP index, with a 220 basis point effect per standard deviation, and it survives every other predictor. Three: it beats the dividend yield and the rest out of sample, with error ratios from 0.90 to 0.99, and it owns horizons up to about a year, with an R-squared of 0.18 at four quarters, while the dividend yield only wins at six years.

MIGUEL: Conclusion?

MEI: Risk premia vary countercyclically at business cycle frequencies, and consumers' own behaviour reveals it. Main limit: the trend coefficients are estimated with the full sample, and the late 1990s show the link can loosen.

MIGUEL: My takeaway: next time the market looks too high, don't check the dividend yield. Check whether your neighbours stopped spending.

MEI: Thanks for listening to The Finance and Economics Papers Podcast.

MIGUEL: See you next time. And remember: consumption is the dividend on everything you own, including yourself.

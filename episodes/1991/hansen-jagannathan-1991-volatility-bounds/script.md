# The Finance and Economics Papers Podcast: The Cup Every Model Must Fit. Hansen and Jagannathan (1991) and the Volatility Bounds

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Hansen, L. P., & Jagannathan, R. (1991). Implications of security market data for models of dynamic economies. *Journal of Political Economy*, 99(2), 225-262.
- **Read the paper:** https://doi.org/10.1086/261749
- **Topics:** Asset pricing; stochastic discount factor; volatility bounds; equity premium puzzle; mean-variance frontier
- **Length:** 27 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, Lars Peter Hansen and Ravi Jagannathan, "Implications of security market data for models of dynamic economies," Journal of Political Economy, April 1991. Thirty-eight pages, and the paper that turned the equity premium puzzle from a complaint about one model into a test that every model has to pass.

MIGUEL: Thirty-eight pages. With an appendix full of lemmas, I checked.

MEI: Here's the hook. Every asset pricing model says the same thing: the price of an asset is the expected value of its payoff, times a weight that is high in bad times and low in good times. Hansen and Jagannathan ask: without choosing a model, what do stock and bond prices tell us about that weight? The answer is a picture. A cup-shaped region. If your model's weight does not land inside the cup, your model is wrong. And in 1991, almost nothing did.

MIGUEL: A cup. Models go in the cup. Who drew the cup?

MEI: Lars Peter Hansen was at the University of Chicago, and he still is. He did his PhD at Minnesota in 1978, with Christopher Sims as his advisor. In 1982 he published the paper that invented the generalized method of moments, GMM. In 2013 he shared the Nobel prize with Eugene Fama and Robert Shiller, for what the committee called the empirical analysis of asset prices.

MIGUEL: Hansen, Fama and Shiller. Three people who agree on nothing, sharing a prize.

MEI: Ravi Jagannathan was at the University of Minnesota and the Federal Reserve Bank of Minneapolis. He is a mechanical engineer by training, from the University of Madras, then an MBA from the Indian Institute of Management in Ahmedabad, then a PhD at Carnegie Mellon in 1983. He later returned to Northwestern's Kellogg School, where he holds the CME Group and John F. Sandner chair, and he gave us the conditional CAPM with Zhenyu Wang in 1996.

MIGUEL: Engineer, then finance. That explains the lemmas.

MEI: One story from the first page. Hansen wrote part of this paper while visiting Stanford, and the acknowledgments thank, quote, "especially John Cochrane and John Heaton." Okay, let's start with the weight.

## The problem

MIGUEL: Let's start with the weight. What is this thing that every model agrees on?

MEI: The intertemporal marginal rate of substitution. The paper calls it the IMRS, and everyone today calls it the stochastic discount factor, or the pricing kernel. Three names, one object. It's the ratio of how much you value a unit of consumption tomorrow to how much you value it today.

MIGUEL: Translate, please.

MEI: Imagine two states of the world next year. In one, there's a recession and you're broke. In the other, you got a bonus. A dollar paid to you in the recession is worth a lot. A dollar paid to you after the bonus is worth less, because you already have plenty. The pricing kernel is that valuation, state by state. The authors say that in every model in their class, the price of any asset equals the expectation of its payoff times the kernel.

MIGUEL: So an asset that pays off in recessions is expensive, because its payoffs get a big weight.

MEI: And an asset that pays off when you're already rich is cheap. Stocks are that second kind, which is why they must offer a premium.

MIGUEL: And the problem is?

MEI: The problem is that we can't see the kernel. If there were a traded security for every possible state of the world, you could read the kernel off the prices. The authors say that if markets were complete in that sense, the kernel of every consumer could be inferred. But markets aren't complete, and an econometrician only ever sees a handful of securities. So the data alone can't tell you what the kernel is.

MIGUEL: So what did people do before this paper?

MEI: The parametric approach. You write down a model. The consumer has power utility, the kernel is the consumption growth ratio raised to some power, you estimate the power, and you test whether the pricing equation holds. Hansen and Singleton did that in 1982, with GMM. And the models got rejected.

MIGUEL: Rejected how?

MEI: Statistically, with a test statistic and a p-value. And here's what bothered Hansen and Jagannathan. A rejection tells you the model failed. It doesn't tell you why. Not volatile enough? Wrong mean? Wrong shape? The test says "no," and shrugs.

MIGUEL: Like a professor who writes "wrong" on your exam and no comment.

MEI: So the paper goes, in their words, "to another extreme." Assume as little as possible about the kernel. Just two things.

MIGUEL: Which two?

MEI: Restriction one: the law of one price. The pricing equation holds, so two portfolios with the same payoff have the same price. Restriction two: the kernel is strictly positive. That's the absence of arbitrage. A payoff that is never negative and sometimes positive must cost something.

MIGUEL: And with just those two, you can't identify the kernel. You said so.

MEI: You can't identify it. But you can bound it. Here's the key sentence of the introduction. When the kernel is constant, two portfolios with the same price must have the same expected payoff. In the data, portfolios with the same price have very different expected payoffs. Stocks and bills both cost a dollar, and stocks pay much more on average. Therefore the kernel must vary. And the more the expected payoffs differ, the more it must vary.

MIGUEL: So the equity premium is evidence that the weight jumps around.

MEI: That's the whole paper in one sentence. Now they make it precise.

## The setup

MIGUEL: Okay, setup. What do they need to make this work?

MEI: Very little. A list of asset payoffs, and their prices. Payoffs are what you get next period, prices are what you pay today.

MIGUEL: And the kernel is one for everybody?

MEI: Not necessarily. They allow consumers with different preferences and different information. Each has their own kernel. But every one of them prices the traded assets correctly, so every one of them satisfies the bound. That's why the title says "models of dynamic economies," plural.

MIGUEL: What about information? Prices today depend on what people know today.

MEI: The pricing equation holds conditional on what investors know. Average over time and, by the law of iterated expectations, it also holds unconditionally. So they work with unconditional means and covariances, which you can estimate with time series averages.

MIGUEL: Law of iterated expectations. The average of the conditional averages is the overall average.

MEI: Perfect. They note this loses some information, and that a follow-up paper with Gallant and Tauchen shows how to get it back. For now, means and covariances of payoffs and prices. That's the whole input.

MIGUEL: No consumption data?

MEI: None, for the bound itself. Consumption only enters later, when they plug specific models in to see whether they fit. That's the point of the title: implications of security market data.

## The mechanics: the bound with a safe asset

MIGUEL: Alright. Build me the cup. Start simple.

MEI: Simplest case: suppose one of the traded payoffs is riskless. It pays one unit next period no matter what. Then two things follow. First, every kernel that prices the assets has the same mean, and that mean is the price of the riskless payoff.

MIGUEL: Why?

MEI: Because the price of a sure one is the expectation of the kernel times one. So the mean of the kernel is pinned down. It's one over the gross riskless rate.

MIGUEL: Okay. And the second thing?

MEI: The second thing is the construction at the heart of the paper. Among all the random variables that price the assets correctly, find the one that is itself a portfolio of the assets. A linear combination of the payoffs. They call it m-star. And you can compute it from the data: it depends only on the second moments of the payoffs and the mean of the prices.

MIGUEL: Wait. The kernel is supposed to be about marginal utility, and you're building it out of stock returns?

MEI: Not the kernel. A stand-in. Here's the beautiful argument. Take any true kernel, from any model. The difference between it and m-star is uncorrelated with every payoff. It's like a regression: m-star is the fitted value of the kernel on the asset payoffs, and the rest is the residual. And variance equals the variance of the fitted part plus the variance of the residual.

MIGUEL: So the variance of any true kernel is at least the variance of m-star.

MEI: That's the bound. And it's the tightest possible one, because m-star itself satisfies the pricing equation.

MIGUEL: Let me say it back. Any kernel that prices these assets must be at least as volatile as the portfolio that mimics it. Because the kernel is that portfolio plus noise, and noise only adds variance.

MEI: Textbook. You just did section three A.

## The mechanics: no safe asset, and the cup

MIGUEL: But usually there is no truly riskless asset. Treasury bills are nominal, and inflation is uncertain.

MEI: Right, and this is where the cup comes from. Without a riskless payoff, the mean of the kernel is not pinned down. So they pretend. Pick a hypothetical price for a riskless payoff, add that payoff to the list of assets, and you're back in the easy case: you can compute the minimum standard deviation for a kernel with that mean.

MIGUEL: And then?

MEI: Then do it again for another hypothetical mean. And another. Plot mean on the horizontal axis and standard deviation on the vertical, and those minimum points trace a curve. Everything above the curve is allowed. Everything below is impossible.

MIGUEL: And the curve is shaped like a cup.

MEI: Like a cup, or a U, or a parabola. The paper has a formula for it, equation twelve, and I'll describe it rather than read it. The height of the curve at a given mean is the square root of a quadratic form. The thing being squared is the gap between the actual average prices and the prices you'd get if investors were risk neutral with that mean, weighted by the inverse covariance of the payoffs.

MIGUEL: So the farther the real prices are from risk-neutral prices, the higher the cup.

MEI: Exactly their interpretation. Big deviations from risk neutrality mean a lot of risk adjustment is happening, which means a volatile kernel. The bottom of the cup is the mean where risk-neutral prices come closest to the real ones. And the bound depends only on three things: average prices, average payoffs, and the covariance matrix of payoffs. No consumption, no utility function.

MIGUEL: So I can draw this cup with a spreadsheet of returns.

MEI: You can. People do it as a homework exercise now.

## The mechanics: the duality with the Sharpe ratio

MIGUEL: You keep saying this connects to things I already know. Where's the connection?

MEI: Section three C, and it's my favorite part. Think of the mean-variance frontier for asset returns, the one from the CAPM. Hansen and Jagannathan show that the cup for kernels is the dual of that frontier: every point on one corresponds to a point on the other. And the link has a name you know. With a riskless asset, the bound says: the standard deviation of the kernel, divided by its mean, is at least the Sharpe ratio of the best portfolio you can build.

MIGUEL: The Sharpe ratio. Excess return divided by standard deviation.

MEI: The maximum Sharpe ratio across all portfolios, which is the slope of the mean-standard deviation frontier. So here is the plain-words version of the whole paper. The kernel must be at least as volatile, relative to its mean, as the best risk-reward trade-off the market offers.

MIGUEL: Let me try the intuition. If the market offers a portfolio with a huge Sharpe ratio, that means someone is being paid a lot per unit of risk. For a model to explain that, its investor must care a lot about that risk. Caring a lot means marginal utility swings a lot. Swinging marginal utility means a volatile kernel.

MEI: That is exactly right, and it's why the equity premium is a kernel volatility puzzle. A six percent premium with a twenty percent standard deviation is a Sharpe ratio around 0.3. The kernel's standard deviation divided by its mean must be at least 0.3. And the mean of the kernel is about one, since it's one over a gross interest rate close to one.

MIGUEL: So the kernel needs a standard deviation of at least thirty percent. Per year.

MEI: With a kernel built from consumption growth, that's a lot. Consumption growth has a standard deviation of a few percent. To get thirty percent you need to raise it to a big power, which means huge risk aversion. The cup is the equity premium puzzle, drawn without choosing a model.

MIGUEL: And it gets worse if you're clever?

MEI: Footnote five. Use conditioning information and you can build portfolios with higher Sharpe ratios, which raises the cup. They cite Jagannathan's work with Breen and Glosten: Treasury bill information predicts stock returns well enough to build a portfolio with the same average return as the market but half the variability.

MIGUEL: Same return, half the risk, double the Sharpe ratio, higher cup. Ouch.

## The mechanics: positivity and options

MIGUEL: We've only used restriction one. What about the kernel being positive?

MEI: Section four. The problem with m-star is that it's a linear combination of payoffs, and a linear combination of stock returns can go negative. A kernel can't. Marginal utility is positive. So they ask: among nonnegative random variables that price the assets, which one has the smallest variance?

MIGUEL: And it's no longer a portfolio.

MEI: It's a portfolio with its negative part chopped off. The maximum of a portfolio payoff and zero. And they point out what that is: a call option on the portfolio. Or a put, depending on the sign. The minimum-variance positive kernel looks like an option on a portfolio of the assets.

MIGUEL: Options. In a paper about marginal utility. That's a crossover episode.

MEI: And they connect it to Harrison and Kreps on when a pricing rule can be extended without creating arbitrage. The appendix uses the Hahn-Banach theorem. That's where your lemmas live.

MIGUEL: And what does positivity buy you in practice?

MEI: A tighter cup, but a harder computation. The new region sits inside the old one. Figure four draws both with the same annual data. Near the bottom of the cup, they coincide. They separate where the bound is already steep, because that's where the minimum-variance portfolio is negative a lot of the time, so chopping off the negative part changes it a lot.

MIGUEL: So positivity bites exactly where the data is already screaming.

MEI: And one more thing: the mean of the kernel can't be anything. If some portfolio pays at most one unit in every state and costs more than your hypothetical riskless price, that's an arbitrage. So positivity restricts the allowed means to an interval, the classic arbitrage bounds from option pricing.

MIGUEL: Alright. Cup built, with and without positivity. Now put some models in it.

## The numbers: annual data

MEI: Figure one, the one everyone remembers. Annual data from 1891 to 1985, stocks and bonds, the series Campbell and Shiller used in 1988. The shaded cup is the admissible region. The bottom of the cup is a bit below a mean of one, and the standard deviation there is around 0.2 to 0.3.

MIGUEL: And the model?

MEI: The standard model. One representative consumer, power utility, discount factor 0.95 a year. The kernel is the consumption growth ratio raised to a power, times 0.95. The authors write the curvature as gamma, with negative values, so a gamma of minus ten means a risk aversion of ten. They compute the mean and standard deviation of that kernel for every gamma from zero to minus thirty, and plot each as a little box.

MIGUEL: And where are the boxes?

MEI: With gamma at zero, the kernel is a constant 0.95, standard deviation zero. Way outside the cup, on the floor. As risk aversion rises, the boxes move. The standard deviation goes up, which is what you need. But the mean first falls, moving away from the cup, and only later rises back.

MIGUEL: Why does the mean fall first?

MEI: Because consumption usually grows. Raising a number above one to a large negative power gives a small number. So for most years the kernel shrinks, and the average shrinks with it. Only when risk aversion is very high do the few bad years, with falling consumption, dominate the average and pull it back up.

MIGUEL: So the boxes trace a hook. Down and right first, then up.

MEI: And only at the high end of their range, with risk aversion approaching thirty, does the hook finally enter the shaded region. The authors say the boxes are in the admissible region "for large" gamma. By then the kernel has a standard deviation above one.

MIGUEL: Above one. The weight on a dollar swings by more than a hundred percent from year to year.

MEI: That is what six percent a year demands.

## The numbers: monthly data and habits

MIGUEL: What about more recent data?

MEI: Figure five. Monthly data from March 1959 to December 1986. The one-month real return on Treasury bills, and the real value-weighted return on the New York Stock Exchange, plus six more payoffs built by scaling those two with lagged returns and lagged consumption growth. That scaling is how they sneak in conditioning information.

MIGUEL: And the standard model?

MEI: Hopeless. The cup bottoms out around 0.15, near a mean of one. With separable power utility and risk aversion from zero to fourteen, the boxes crawl along the floor. The standard deviation never gets above about 0.06. And the mean just keeps falling. The authors say the curve doesn't even turn around until risk aversion is near one hundred.

MIGUEL: One hundred. That's not a consumer, that's a smoke detector.

MEI: And there's a reason it's worse than the annual data. The monthly sample starts in 1959. No Great Depression. No big consumption drops. The authors say the absence of bad events in the monthly data is why the hook doesn't turn. And footnote thirteen adds a wonderful caveat: if consumers fear rare disasters that didn't happen in the sample, the sample volatility of the kernel understates the true volatility. They cite Rietz 1988.

MIGUEL: The peso problem. People price in a crash that hasn't shown up yet.

MEI: So they try two variations on preferences. In both, what gives you utility is not this month's consumption alone but this month's plus a fraction theta of last month's. If theta is positive, consumption is durable: last month's dinner still feeds you a bit. If theta is negative, there's habit: last month's dinner raised your expectations, so this month's feels smaller.

MIGUEL: Durability smooths the kernel, habit roughens it.

MEI: Exactly as predicted. With theta at plus one half, the circles sit almost on top of the boxes. Durability barely changes anything. With theta at minus one half, the triangles shoot up. The standard deviation climbs toward 0.2 with risk aversion around fourteen, and the hook turns around at a risk aversion near seven instead of a hundred.

MIGUEL: So habit gets you to the cup with far less risk aversion. Is that the answer?

MEI: Careful. They say the case for habit "is appealing," but being inside the cup is necessary, not sufficient. A kernel can have the right mean and standard deviation and still fail the pricing equation, because the bound only uses two moments. And they cite Gallant, Hansen and Tauchen, who find strong statistical evidence that these habit kernels violate restriction one.

MIGUEL: Inside the cup, but still wrong.

MEI: The cup is a screen, not a certificate. Fail it and you're dead. Pass it and you've earned a closer look.

## The numbers: logs, the cross, and Treasury bills

MIGUEL: There's a little cross in figures one and five. What is it?

MEI: Logarithmic utility. With log preferences, the kernel equals one over the return on the wealth portfolio. That's an old result from Rubinstein. So they use one over the stock market return as the kernel: the reciprocal of the S&P 500 return in the annual data, the reciprocal of the NYSE return in the monthly data. That's the cross.

MIGUEL: And where does it land?

MEI: Close. In both figures the cross sits just outside the cup, near the bottom. And once they account for sampling error, footnote fourteen, the test statistics are small: a chi-square of 1.40 with a p-value of 0.24 for the annual data, 4.88 with a p-value of 0.30 for the monthly data. They say there is very little evidence against the log model satisfying restriction one.

MIGUEL: Hold on. The log investor, risk aversion of one, nearly passes?

MEI: Nearly, as a statistical matter, when the kernel is the market return. The trick is that the market return is far more volatile than consumption growth. If wealth is the stock market, log utility delivers a volatile kernel. The problem is that consumption isn't that volatile, so the two stories don't match.

MIGUEL: And then they go after Treasury bills.

MEI: Figure six, and this is the result they call "quite a challenge." Three-month holding returns on three, six, nine and twelve-month Treasury bills, July 1964 to December 1986. And the cup is enormous. For a kernel with a mean near one, the standard deviation bound is near one.

MIGUEL: Near one. From Treasury bills. The boring asset.

MEI: Because the frontier built from bills is very steep. Holding a longer bill for three months earns a bit more than holding a shorter one, and the extra risk is tiny. Small premium, tinier risk, huge Sharpe ratio, huge bound. And positivity bites hard here.

MIGUEL: And the standard model?

MEI: For comparison, the quarterly version of the standard kernel, with risk aversion from zero to fourteen, runs from a mean of one and a standard deviation of zero to a mean of 0.90 and a standard deviation of 0.08. Against a bound near one.

MIGUEL: Zero point zero eight, against one. That's not a miss, that's a different sport.

MEI: They do offer an escape. Short bills are often held to maturity as a substitute for cash, so they provide liquidity services that don't show up in measured returns. If part of a short bill's return is convenience, the measured premium on longer bills is overstated, and so is the bound. They point to monetary models as the place to look.

## Limits

MIGUEL: So what do they concede?

MEI: Three things, in the conclusion. First, sampling error. The cups are drawn from sample averages, so the bound is a noisy estimate. A companion paper, Hansen and Jagannathan 1990, develops the large-sample theory to test whether a model is really outside the cup.

MIGUEL: So the cup has fuzzy edges.

MEI: Second, the bound only uses means and standard deviations. The full distribution is restricted too, and they point to Karl Snow's work on higher moments. Third, you don't need a time series of the kernel. A model's implied mean and standard deviation are enough, so the diagnostic works for models with measurement error, seasonality, and time aggregation.

MIGUEL: And what did people do with it?

MEI: Everything. The result is known today as the Hansen-Jagannathan bound. The cup is in every graduate asset pricing textbook, and every new model since, habit, long-run risk, rare disasters, heterogeneous agents, gets plotted against it as a first check. The idea that the equity premium is really a statement about the Sharpe ratio, and therefore about kernel volatility, comes from here.

MIGUEL: One last thing. Shiller. You said the prize was shared with Shiller.

MEI: And the paper credits him. The authors say the existence of volatility bounds was "originally noted by Shiller" in 1982, as a diagnostic for a specific model with two assets. Hansen and Jagannathan made it general, sharper, and model-free. Twenty-two years later the two of them stood on the same stage in Stockholm.

MIGUEL: A footnote in 1991, a Nobel in 2013. That's a long game.

## Wrap-up: the recap

MIGUEL: Okay, quick recap before we go. Give me the whole paper in one minute.

MEI: Deal. The question: without committing to a specific model, what do asset prices tell us about the pricing kernel, the weight that turns payoffs into prices?

MIGUEL: And the method?

MEI: Two assumptions only: the law of one price and no arbitrage. From the means and covariances of asset payoffs and prices, they construct, for every possible mean of the kernel, the smallest standard deviation it could have. That traces a cup-shaped admissible region, the dual of the mean-variance frontier: the kernel's volatility relative to its mean must exceed the highest Sharpe ratio in the market. Positivity sharpens the cup and turns the minimum-variance kernel into an option on a portfolio.

MIGUEL: Main takeaways?

MEI: One: with annual US data from 1891 to 1985, the standard power utility kernel only enters the cup with very high risk aversion, and a standard deviation above one. Two: with monthly data since 1959, it never gets close, because the sample has no disasters; habit preferences help a lot, durability doesn't. Three: Treasury bill data alone imply a bound near one, against a model value of 0.08.

MIGUEL: And the conclusion?

MEI: Asset market data are anomalous for a whole class of models at once, not just one. The main limit is that the bound is estimated with sampling error, and that being inside the cup is necessary but not sufficient.

MIGUEL: And my takeaway: before you fall in love with your model, draw the cup. If your kernel's on the floor, it's not a model, it's a doorstop.

MEI: Thanks for listening to The Finance and Economics Papers Podcast.

MIGUEL: See you next time. And remember: the Sharpe ratio sets the bar, and the bar is in the cup.

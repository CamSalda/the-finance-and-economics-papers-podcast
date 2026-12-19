# The Finance and Economics Papers Podcast: Small Shocks, Long Shadows. Bansal and Yaron (2004) and Long-Run Risk

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Bansal, R., & Yaron, A. (2004). Risks for the long run: A potential resolution of asset pricing puzzles. *The Journal of Finance*, 59(4), 1481-1509.
- **Read the paper:** https://doi.org/10.1111/j.1540-6261.2004.00670.x
- **Topics:** Asset pricing; equity premium puzzle; long-run risk; recursive utility; stochastic volatility; return predictability
- **Length:** 28 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, the paper that hid the equity premium inside a number nobody can measure. Ravi Bansal and Amir Yaron, "Risks for the long run: A potential resolution of asset pricing puzzles," Journal of Finance, August 2004. Twenty-nine pages, six tables, and an appendix with twenty-nine equations.

MIGUEL: "A potential resolution." That's a very careful title.

MEI: It's a careful paper. Here's the hook. Take consumption growth. Make it almost pure noise, with one tiny ingredient: a persistent component in expected growth so small that it explains four percent of monthly variation. Statistically, you cannot tell that process from a random walk. But feed it to an investor who cares about the long run, and the equity premium goes from minus zero point seven percent to six point eight. The same data, a different story about what's inside them.

MIGUEL: Minus zero point seven? Stocks paying less than bills?

MEI: With pure noise and these preferences, yes. We'll get there. Who are the authors?

MEI: Ravi Bansal is the J.B. Fuqua Professor of Finance and Economics at Duke, with a PhD from Carnegie Mellon and a research associate post at the NBER. His work on long-run risks was cited in the scientific background for the 2013 Nobel prize. Amir Yaron was at Wharton, appointed associate professor the year this came out, with a Chicago PhD from 1994. In December 2018 he became Governor of the Bank of Israel, and in 2019 he received the Stephen A. Ross Prize in financial economics for this line of work.

MIGUEL: A central bank governor who built a model where uncertainty itself is priced. That seems fitting.

MEI: The acknowledgments read like a syllabus: Lars Hansen and Andy Abel get special thanks, then Campbell, Cochrane, Heaton, Sargent, and seminars from Berkeley to Tel Aviv. And the abstract gives the whole thesis in one sentence: "financial markets dislike economic uncertainty and better long-run growth prospects raise equity prices."

MIGUEL: So the model has two engines. Growth prospects and uncertainty.

MEI: Two engines and one gearbox, which is the Epstein and Zin preference structure. Let's start with what needed explaining.

## The problem

MIGUEL: What's the list of puzzles?

MEI: The first paragraph gives four. The equity premium of about six percent and the low risk-free rate, from Mehra and Prescott, Weil, and Hansen and Jagannathan. Market volatility of nineteen percent a year, which Shiller and LeRoy and Porter showed is hard to justify from dividends. Conditional volatility that moves over time and is very persistent. And price-dividend ratios that predict long-horizon returns. The paper adds a fifth that it documents itself: consumption volatility and future price-dividend ratios are negatively correlated. When uncertainty rises, prices fall.

MIGUEL: And the standard model fails on all of them?

MEI: The standard model is a representative agent with power utility and consumption growth that is independent across periods. With that setup, the premium is risk aversion times the covariance of returns with consumption growth, and that covariance is tiny. You get Mehra and Prescott's puzzle. Nothing moves over time, so no predictability, no time-varying volatility, nothing.

MIGUEL: So what's the paper's move?

MEI: Change two things. Change the preferences, so the agent cares about news about the future and not only about today's consumption. And change the consumption process, so that there is news about the future worth caring about. Neither alone works. Weil used the Epstein-Zin preferences with independent growth and got nowhere. Bansal and Yaron make the point explicitly on page 1496: with independent growth, "the risks associated with fluctuating expected growth and economic uncertainty are absent."

MIGUEL: And the consumption process change is the tiny persistent component.

MEI: Here's the subtle part. The authors cite Shephard and Harvey, who showed that in finite samples it is "very difficult to distinguish between a purely i.i.d. process and one which incorporates a small persistent component." Annual consumption growth has small autocorrelations. The paper's process also has small autocorrelations. The econometrician cannot tell them apart. Yet the asset pricing implications, in the authors' words, are "vastly different."

MIGUEL: That's either very clever or a little suspicious.

MEI: Both, and the paper knows it. Hold that thought for the limits.

## The ingredients

MIGUEL: Walk me through the preferences first.

MEI: Epstein and Zin, 1989, with Weil. Two separate parameters. Gamma is risk aversion, how much you dislike a gamble today. Psi is the intertemporal elasticity of substitution, how willing you are to move consumption across time. Power utility forces psi to equal one over gamma. These preferences let both be above one. The paper's main results use gamma of ten and psi of one point five.

MIGUEL: Ten is high.

MEI: They defend it with Mehra and Prescott themselves, who said ten is a reasonable upper bound. The IES of one point five is more controversial, because Hall in 1988 estimated it well below one. The paper has an answer to Hall later, so park that too.

MIGUEL: What does the pricing kernel look like?

MEI: Equation 3. The log of the marginal rate of substitution is theta times log delta, minus theta over psi times consumption growth, plus theta minus one times the return on the wealth portfolio. Theta is one minus gamma, divided by one minus one over psi. With gamma ten and psi one point five, theta is negative, about minus twenty-seven. When theta equals one you're back to power utility and the return term vanishes.

MIGUEL: So with these preferences the kernel depends on the return on total wealth, and that return depends on news about the future.

MEI: Exactly. That's the channel. Now the consumption process, equation 4. There's a small state variable x, the expected growth rate, which follows an autoregression with persistence rho. Consumption growth is a constant mu plus x plus noise. Dividend growth is a constant plus phi times x plus a bigger noise. Three independent shocks.

MIGUEL: Numbers.

MEI: Monthly. Mu is zero point zero zero one five, so one point eight percent a year. Rho is zero point nine seven nine. Sigma, the monthly consumption shock, is zero point zero zero seven eight. Phi-e, the loading of x on its shock, is zero point zero four four, so the shock to expected growth is four point four percent as big as the shock to realized growth. Phi, the dividend leverage, is three. And phi-d, the extra dividend noise, is four point five.

MIGUEL: Rho of zero point nine seven nine a month. What's the half-life?

MEI: About thirty-three months. Barsky and DeLong had used rho of one, a permanent shock. The authors choose zero point nine seven nine to keep expected growth stationary while still allowing "large dividend elasticity of equity prices and equity risk premia."

MIGUEL: And how much of consumption growth does x explain?

MEI: The monthly R squared is four point four percent. That's the whole trick. Ninety-five percent of monthly consumption growth is noise you cannot forecast. The five percent you can forecast is persistent, and persistence is what a long-horizon investor prices.

MIGUEL: Now how do prices respond to x?

MEI: Equation 5, the cleanest line in the paper. The log price-consumption ratio equals a constant plus A1 times x. And A1 equals one minus one over psi, divided by one minus kappa-one times rho. The sign of A1 is the sign of one minus one over psi. So A1 is positive if and only if the IES exceeds one.

MIGUEL: Translate.

MEI: Good news about future growth arrives. Two effects. The substitution effect: future returns look better, so buy more assets, prices rise. The wealth effect: you're richer, so consume more now, sell assets, prices fall. With IES above one, substitution wins and prices rise on good news. With power utility and risk aversion above one, the IES is below one, A1 is negative, and good news about growth lowers stock prices. Footnote 7 says it plainly: higher expected growth raises the risk-free rate so much that discounting dominates.

MIGUEL: So in the power utility world, a growth boom is bad for the stock market. That's backwards.

MEI: Which is why the IES has to be above one, and why the paper keeps saying so. And the denominator, one minus kappa-one rho, is what makes small shocks big. Kappa-one is about zero point nine nine seven, rho is zero point nine seven nine, so the denominator is around zero point zero two. Divide by that and a tiny shock to x moves prices a lot.

MIGUEL: And the dividend claim?

MEI: Same formula with phi in place of one. A1m equals phi minus one over psi, over one minus kappa-one-m rho. With phi of three, A1m is bigger than A1, so the market reacts more to growth news than the consumption claim does.

MIGUEL: Now the risk premium.

MEI: Equation 6 gives the innovation in the pricing kernel: a loading on the short-run consumption shock, and a loading on the long-run growth shock. The long-run loading contains the same one over one minus kappa-one rho, so, as they say, the kernel's exposure to expected growth news "rises as the permanence parameter rho rises." Equation 7 gives the premium: the market's exposure to growth news, times the price of that risk, times sigma squared, minus a Jensen term. Both the exposure and the price rise with rho.

MIGUEL: And in case one, with constant volatility, the premium is constant.

MEI: Constant premium, constant volatility, constant Sharpe ratio. No predictability. So they add the second engine.

## The second engine

MIGUEL: Fluctuating economic uncertainty.

MEI: Equation 8. Replace the constant sigma with a sigma-t that follows its own autoregression, with persistence nu-one and its own shock. Now the kernel innovation, equation 10, has three terms: short-run consumption news, long-run growth news, and volatility news. The volatility loading is one minus theta, times A2, times kappa-one.

MIGUEL: What does A2 do?

MEI: Equation 9. It's the sensitivity of the price-consumption ratio to volatility. Two features. First, if both the IES and risk aversion exceed one, theta is negative and A2 is negative. A rise in uncertainty lowers prices. That's the fact from the first page. Second, A2 has one minus kappa-one nu-one in the denominator, so persistent volatility matters much more than transitory volatility, same logic as before.

MIGUEL: And under power utility?

MEI: Footnote 8. With power utility, theta is one, the volatility loading is zero, and volatility shocks are not priced at all, even though they are there. That's the second reason you need Epstein-Zin. The first engine gives you the level of the premium. The second gives you a premium that moves with sigma-t, so the Sharpe ratio is time-varying and risk premia are higher in bad times.

MIGUEL: Define bad times.

MEI: Periods of high consumption volatility, which in the data are recessions. Market volatility in the model is a linear function of consumption volatility with a large coefficient, so when consumption gets noisy the market gets much noisier, and the premium rises at the same time. That matches Fama and French's 1989 finding that risk premia are countercyclical. Prices fall when uncertainty rises, and the expected return from that lower price is higher. Both facts come from the same negative A2.

MIGUEL: What about the risk-free rate?

MEI: The level is the rate of time preference plus average growth divided by the IES. A high IES keeps it low. The variance of the risk-free rate comes from the variance of expected growth divided by psi squared, so a high IES also keeps it stable. Equation A29 in the appendix. Two birds, one parameter.

## The data check

MIGUEL: Before results, do the data look like this process?

MEI: Table I. Real per capita consumption of nondurables and services from the BEA, 1929 to 1998, seventy years, the longest series available. Dividends and the value-weighted market from CRSP. They simulate the model a thousand times, each with eight hundred and forty months, aggregate to annual, and compare.

MIGUEL: Why monthly decisions and annual data?

MEI: Following Campbell and Cochrane and Kandel and Stambaugh. The agent decides monthly, but monthly consumption data are noisy and seasonal, so the model is judged on what it implies once you add up twelve months. And they compare with simulations rather than population values because autocorrelations and variance ratios are biased in samples of seventy years, which is a point from Hurwicz in 1950 and Ansley and Newbold in 1980. Eight hundred and forty months is exactly the seventy annual observations they have.

MIGUEL: And the postwar sample? People always say consumption got smoother.

MEI: Footnote 11. The first-order autocorrelation of annual consumption growth is zero point three eight for 1951 to 1999 and zero point four four for 1961 to 1999. Both sit inside the model's five percent confidence band. The persistence they need is in the postwar data too.

MIGUEL: And the main comparison?

MEI: Mean growth one point eight percent, standard deviation two point nine. The model gives two point seven two. First-order autocorrelation zero point four nine in the data, zero point four eight in the model. Second-order zero point one five versus zero point two three. The variance ratio at five years is two point zero one in the data, two point two six in the model. Dividend volatility eleven point four nine versus ten point nine six. Dividend autocorrelation zero point two one versus zero point three three.

MIGUEL: The correlation between consumption and dividends?

MEI: Zero point five five in the data, zero point three one in the model. Within one standard error, but low, and they say the low value is "a conservative estimate," because raising it raises the premium. Every data point sits inside the model's five-to-ninety-five percent band.

MIGUEL: And the volatility part?

MEI: Table III, panel A. Regress annual consumption growth on five lags, take the absolute residuals, compute variance ratios. If volatility were constant those ratios would be flat at one. They rise: zero point nine five at two years, one point two six at five, one point seven five at ten. Panel B: today's price-dividend ratio predicts future absolute residuals with negative coefficients, minus zero point one one at one year, minus zero point one zero at three, minus zero point zero eight at five, t-statistics around two, R squared around five percent. High prices today forecast calm consumption tomorrow.

MIGUEL: So uncertainty is in the data, and it's in prices.

## The results

MIGUEL: Table II. Give me the case-one numbers.

MEI: Panel A, with the Table I parameters and delta of zero point nine nine eight. Gamma ten, IES one point five: equity premium four point two zero percent, risk-free rate one point three four, market volatility sixteen point two one, risk-free volatility zero point three nine. Gamma seven point five and IES one point five: premium two point seven one. Now flip the IES to zero point five with gamma ten: premium one point one nine, risk-free rate four point eight nine, risk-free volatility one point one seven.

MIGUEL: So cutting the IES from one point five to zero point five takes away three quarters of the premium and triples the risk-free rate.

MEI: Yes. The IES is doing as much work as risk aversion. Panel B raises the dividend leverage phi to three point five, and the gamma-ten premium goes to five point one zero with volatility eighteen point two three.

MIGUEL: And panel C, the one with the minus sign.

MEI: Panel C sets rho and phi-e to zero, so consumption growth is independent across time. The premium is minus zero point seven four percent, at every combination of gamma and psi.

MIGUEL: Why negative?

MEI: Because in their baseline the dividend shocks are independent of the consumption shocks. With no persistent component, the covariance between dividends and consumption is zero, and the premium is just minus half the variance of the return, the Jensen term. If you allow a zero point two five correlation between the monthly shocks, the premium becomes zero point zero eight percent a year. That's Weil's number, that's Mehra and Prescott's number. The same preferences that give you four percent with long-run risk give you nothing without it.

MIGUEL: Now turn on the uncertainty engine.

MEI: Table IV. Nu-one, the persistence of volatility, is zero point nine eight seven. The volatility shock sigma-w is zero point two three times ten to the minus five. Predictable variation in realized volatility is five point five percent. IES one point five, phi three.

MIGUEL: And?

MEI: Gamma ten. Equity premium six point eight four, data six point three three. Risk-free rate zero point nine three, data zero point eight six. Market volatility eighteen point six five, data nineteen point four two. Risk-free volatility zero point five seven, data zero point nine seven. Mean price-dividend ratio nineteen point nine eight, data twenty-six point five six. Volatility of the log price-dividend ratio zero point two one, data zero point two nine. First autocorrelation zero point eight two, data zero point eight one. Second, zero point six seven, data zero point six four.

MIGUEL: That's all of them. Even the persistence of the price-dividend ratio.

MEI: And at gamma seven point five the premium is four point zero one, so risk aversion mainly sets the level. Comparing Tables II and IV at gamma ten, uncertainty adds about two and a half points of premium. The authors note that allowing correlated shocks would raise the premium further, so you could get the same numbers with lower risk aversion.

MIGUEL: Where does the premium come from, shock by shock?

MEI: Table V. The maximal Sharpe ratio, which Hansen and Jagannathan showed is the volatility of the kernel, is zero point seven three a year. With independent growth it would be gamma times sigma, zero point two seven. The market's Sharpe ratio is zero point three three, comfortably inside. And the variance of the kernel splits as forty-seven percent from expected growth news, thirty-nine percent from volatility news, and fourteen percent from the short-run consumption shock.

MIGUEL: So the shock that's biggest in the data, the month-to-month noise, prices almost nothing.

MEI: Because it is "not long-lasting." Their words. Fourteen percent for the big noisy shock, eighty-six percent for two tiny persistent ones. That is the paper in one table.

## Predictability and feedback

MIGUEL: The paper claims predictability too. Table VI.

MEI: Panel A regresses excess returns on the log dividend yield at one, three and five years. Data slopes minus zero point zero eight, minus zero point three seven, minus zero point six six. Model slopes minus zero point one eight, minus zero point four seven, minus zero point six six. R squared in the data two, nineteen and thirty-seven percent; in the model five, ten and sixteen. The model's coefficients are within two standard errors of the data.

MIGUEL: And growth rates?

MEI: Panel B. Price-dividend ratios barely predict consumption growth in the data or the model, R squared of one to three percent in the data. Two reasons: the predictable part of growth is small, and the price-dividend ratio is also moved by uncertainty, which has nothing to do with future growth. Panel C: current consumption volatility predicts future price-dividend ratios with negative slopes, minus eight point seven eight at one year in the data, minus three point seven four in the model.

MIGUEL: How much of price movement is returns versus dividends?

MEI: In the data, using Cochrane's decomposition, one hundred and eight percent of price-dividend variation is attributed to expected returns, with a standard error of forty-two, and minus six percent to dividend growth, standard error thirty-one. The model in population says fifty-two percent returns, fifty-four dividend growth. In Monte Carlo samples of the data's size, the model gives about seventy percent to returns. The authors say the sampling error is so large that "economic inference based on this decomposition" is "quite difficult."

MIGUEL: Volatility feedback?

MEI: Market volatility inherits the persistence of consumption volatility, zero point nine eight seven in the model against about zero point nine eight six in monthly return data. Equation 12 shows that return news and volatility news are negatively correlated, minus zero point three two in the model, because higher volatility lowers prices. And the term premium on real bonds is small and slightly negative, so the equity premium is not "a by-product of a large positive term premium." The correlation between returns and consumption is zero point zero four monthly and zero point one five annual, against about zero point two zero annual in the data.

## Hall's regression

MIGUEL: You promised an answer to Hall.

MEI: Section II.C.4. Hall estimated the IES by regressing consumption growth on the risk-free rate. That works if nothing else moves the risk-free rate. But in this model the risk-free rate moves with expected growth and with volatility. So the regression is misspecified. They run Hall's regression inside their model, where the true IES is one point five, and it returns zero point six two.

MIGUEL: So the low estimates might be an artifact of ignoring uncertainty.

MEI: They call it "suggestive of the difficulties in accurately pinning down the IES." And they cite Hansen and Singleton, Attanasio and Weber, Vissing-Jorgensen and Guvenen, who all find values above one.

MIGUEL: And why did Weil and Kandel-Stambaugh fail with the same preferences?

MEI: Weil used independent growth, so there was no long-run news to price. Kandel and Stambaugh had predictable growth and volatility, but the persistence was too low and the IES was close to zero, which puts the model in the region where good news lowers prices and the risk-free rate is too high and too volatile.

## Limits

MIGUEL: Now the suspicious part.

MEI: Four limits, and the authors flag each. First, the whole result lives on rho of zero point nine seven nine, and the paper says that number cannot be distinguished from zero in the data. They show the data are consistent with it. They do not show the data require it.

MIGUEL: Second?

MEI: Dividends. They use cash dividends, like everyone, and footnote 6 admits the model doesn't tie consumption and dividends together, so it is silent on whether they are cointegrated. Other cash flow measures, like earnings, are much better predicted by valuation ratios than dividends are, so the growth predictability results are fragile.

MIGUEL: Third?

MEI: One asymmetry they cannot match. In their model, expected returns and market volatility move together, positively. Glosten, Jagannathan and Runkle, and Whitelaw, find the relation is negative. The unconditional correlation in the model is zero point zero four. They say fixing that "will require significant changes."

MIGUEL: And fourth?

MEI: Footnote 13. The volatility process is normal, so it can go negative, and they replace negative draws with a very small number. That happens in about five percent of realizations. Technical, they say, but it's there.

MIGUEL: And the conclusion?

MEI: Two sentences carry it. The model "is capable of justifying the observed magnitudes of the equity premium, the risk-free rate, and the volatility of the market return, dividend-yield, and the risk-free rate." And about half of the variability in equity prices is due to expected growth and the rest to the cost of capital. They end by noting that Anderson, Hansen and Sargent use the same growth dynamics to motivate robust control, so the small persistent component became a shared object.

## Wrap-up: the recap

MEI: Recap time. Question: can a small persistent component in expected consumption growth, plus time-varying consumption volatility, explain the equity premium, the low risk-free rate, market volatility, and return predictability at once?

MIGUEL: Method: Epstein-Zin preferences with risk aversion ten and IES one point five, a monthly consumption process with an expected growth component of persistence zero point nine seven nine that explains four point four percent of monthly variation, stochastic volatility with persistence zero point nine eight seven, and dividends as a levered claim. Calibrated to BEA and CRSP data from 1929 to 1998, with a thousand simulations.

MEI: Takeaway one: with independent growth the premium is minus zero point seven percent. With the persistent component it is four point two. Add uncertainty and it is six point eight against six point three in the data, with a risk-free rate of zero point nine against zero point nine, and market volatility of eighteen point seven against nineteen point four.

MIGUEL: Takeaway two: the IES above one is doing the work. It makes good growth news raise prices, makes uncertainty lower prices, and keeps the risk-free rate low and stable. Cut the IES to one half and the premium falls to one point two.

MEI: Takeaway three: eighty-six percent of the pricing kernel's variance comes from two tiny persistent shocks, and fourteen percent from the big monthly noise. The maximal Sharpe ratio is zero point seven three against zero point two seven under independent growth.

MIGUEL: Conclusion: markets price the long run, and the long run moves a little, persistently. Main limit: the persistence that drives everything cannot be told apart from zero in seventy years of data, and the model gets the sign of the risk-return relation wrong.

MEI: And the lesson for everyone fitting models: a shock that explains four percent of the variance can explain ninety percent of the price, if it lasts.

MIGUEL: My lesson: I've been worrying about this month's consumption. The model says I should worry about whether next decade's consumption is a bit lower than I thought, and whether I'm sure about that. Thanks. I was sleeping fine.

MEI: That's the premium. Thanks for listening, and go read Bansal and Yaron 2004.

MIGUEL: Twenty-nine pages, one small shock, one long shadow. See you next time.

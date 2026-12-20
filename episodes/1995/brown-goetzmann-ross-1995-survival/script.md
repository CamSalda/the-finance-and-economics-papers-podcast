# The Finance and Economics Papers Podcast: The Market That Survived. Brown, Goetzmann and Ross (1995) and Survivorship in Asset Returns

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Brown, S. J., Goetzmann, W. N., & Ross, S. A. (1995). Survival. *The Journal of Finance*, 50(3), 853-873.
- **Read the paper:** https://doi.org/10.1111/j.1540-6261.1995.tb04039.x
- **Topics:** Survivorship bias; equity premium puzzle; mean reversion; long-horizon returns; event studies; financial history
- **Length:** 20 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, the paper that asked whether a century of American stock returns is evidence, or a lucky draw. Stephen Brown, William Goetzmann and Stephen Ross, "Survival," Journal of Finance, July 1995. Twenty pages, four figures, one simulation, and a one-word title that hides a very uncomfortable idea.

MIGUEL: Which is?

MEI: Here's the hook. Looking back at New York or London is comforting. Stocks beat bonds, markets recovered from every crash. Now think about Russia, China, Germany and Japan. Each had an interruption that keeps it out of the long-run studies. Of thirty-six exchanges operating in 1900, more than half suffered a major hiatus in trading. The markets with unbroken records are mostly former British colonies, which the authors call "almost certainly an accident of political, and perhaps legal, history."

MIGUEL: So when we measure the equity premium on American data, we are measuring the winner.

MEI: And the paper works out, with pencil and paper, how much of the premium and of the famous mean reversion that selection alone can produce. Who are the authors?

MEI: Stephen Brown is at New York University's Stern School. He has a Chicago PhD in finance from 1976, has been at Stern since 1986, now as emeritus, and spent his career on mutual funds and hedge funds. William Goetzmann is at the Yale School of Management, where he is now the Beinecke Professor. Before finance he was an archaeologist and a producer of PBS documentaries. His 1990 Yale PhD was supervised by the third author, and he later wrote Money Changes Everything, a history of finance. Stephen Ross, also at Yale then and later at MIT Sloan, had a Harvard PhD from 1970. Arbitrage pricing theory, the binomial option model, the Cox-Ingersoll-Ross interest rate model and the formal theory of agency are all his. He died in 2017.

MIGUEL: A student, his advisor, and an empiricist, writing about why their own data might be lying to them.

MEI: With thanks in the footnote to Boudoukh, Glosten, MacKinlay, Jorion and White. Let's see what surviving does to a time series.

## The question

MIGUEL: Start with the word. What exactly do they mean by survival?

MEI: Every empirical study in finance is conditioned on the data being available. The authors write that "none more so than studies of long-term market behavior." To test anything about long horizons you want long series, and the longest series belong to the markets that never stopped trading. When the New York Stock Exchange began in 1792, you could also buy shares in Britain, Holland, France, Germany and Austria. Of those, only the United States and Britain give continuous price records.

MIGUEL: What happened to the others?

MEI: Germany and Austria have a major suspension around the Second World War. France had a hyperinflation that makes real return calculations very hard. And footnote two reminds you that even New York and London closed for months during the First World War. Of the thirty-six exchanges from 1900, the ones that trade continuously to this day are mostly Australia, Canada, India, South Africa and the United States.

MIGUEL: Former British colonies.

MEI: Which is why they say the pattern is an accident of history. Their line: "Had the outcome of either world war been different, we might currently be studying the long-term behavior of continental European exchanges." And here is the question that organizes the paper. Does it comfort investors to know that the world's most successful stock market, one that survived two world wars and a global depression, provided a six percent equity premium?

MIGUEL: Put that way, it sounds like asking the lottery winner whether lottery tickets are a good investment.

MEI: The authors say Shiller and Harvey had noticed the issue, but nobody had worked out what survival does to the statistics. That is the contribution: the math of a surviving return history.

## The machine

MIGUEL: So how do you model a market that might die?

MEI: Simply, and they say so. The log price follows a random walk. In their notation, the change in price is a drift term plus volatility times a Brownian shock. Then there is a floor, a reservation price below which the market stops functioning. If the price touches the floor, trading ends and the series disappears. The researcher only ever sees the paths that stayed above the floor for the whole sample.

MIGUEL: And why a floor? Markets usually close because of a war or a revolution.

MEI: They discuss that. Their assumption is that failure or appropriation by the state is "likely to be anticipated by falling prices." They also admit other rules work. A hyperinflation might be an absorbing ceiling, and a revolution might even follow sustained high returns earned by domestic and foreign investors. The floor is called illustrative, by no means definitive.

MIGUEL: Fine. Keep only the paths that stayed above the floor. What changes?

MEI: This is Lemma one, which comes from the probability literature and from an earlier Ross working paper. Conditioning a diffusion on an event like survival leaves the volatility exactly as it was and adds a term to the drift. The extra drift is the volatility squared times the sensitivity of the survival probability to the price, divided by the survival probability itself.

MIGUEL: Can I have that without the Greek?

MEI: Picture the floor as repelling the paths you are allowed to see. Near the floor, a small drop would have killed the series, so every surviving path near the floor must have gone up. Far from the floor, the survival probability barely depends on the price, so the push is small. And the push grows with volatility, because a volatile series needs more luck to survive, and the lucky paths are the ones that rose.

MIGUEL: So even a series with zero true drift looks like it's going up.

MEI: Their words: "even when the underlying process has zero drift, the expected return is positive," and it is "an increasing function of the standard deviation." As the sample grows very long, the conditional drift simplifies to variance divided by the distance from the floor. From that you can solve for the average surviving path, which is a concave curve in time. Figure one draws it for twenty percent annual volatility, starting half a standard deviation and two standard deviations above the floor. Both curves climb fast at first and flatten later.

MIGUEL: Fast early returns, slow late returns. I feel a theme coming.

MEI: Hold that thought. First the premium.

## The spurious premium

MEI: Now allow a positive true drift and look infinitely far ahead. The probability of surviving forever, given the current distance from the floor, has a closed form, and the conditional mean return has a beautiful expression. The observed drift equals the true drift plus two times the true drift times one minus the survival probability, divided by the survival probability.

MIGUEL: So the smaller the chance of survival, the bigger the bonus the survivors appear to earn.

MEI: And now the example that connects to Mehra and Prescott. Suppose the true equity premium is zero, so stocks drift at the riskless rate, four percent. If the long-run survival probability is fifty percent, the formula gives an observed premium of eight percent.

MIGUEL: Eight percent out of nothing.

MEI: Footnote eight gives the benchmark. In Ibbotson's data for 1926 to 1990 the average riskless rate is three point seven percent and the average premium is eight point four. The paper says a survival probability of one half "is perhaps not unreasonable, given the number of stock markets that have survived the past 100 years." Then the milder case: if the true premium is four percent, the same eight percent observed premium corresponds to a survival probability of eighty percent.

MIGUEL: So depending on how safe the market really was, somewhere between half and all of the measured premium could be a selection effect.

MEI: Their claim is careful: this "may go at least part of the way to explaining the equity premium puzzle." The general statement is that for any positive probability of survival, the unconditional premium is lower than what you would measure by averaging over surviving series.

MIGUEL: Let me connect this to another answer to the puzzle. Rietz said a small chance of a huge crash could justify the premium, and Mehra and Prescott replied, show us the catastrophes.

MEI: Footnote nine handles that. When catastrophic events are correlated with market closure, they "will appear much less frequently in surviving economic histories than their ex ante probabilities would indicate." You cannot count the disasters in a sample that was built by excluding them.

MIGUEL: And emerging markets?

MEI: They predict a large measured premium there, because those markets are volatile and have a real chance of failing, and they cite Harvey's finding that volatility goes with high premia. Footnote ten adds a warning: pushing a series further back in time does not shrink the bias. With a fixed floor it makes it worse.

## The illusion of mean reversion

MIGUEL: Back to my theme. Early returns high, late returns low.

MEI: That is exactly section two. If the market survived, average returns at the start of the sample are higher than at the end. So long holding-period returns look negatively autocorrelated, and tests of long-term dependence are, in their words, "typically biased towards the rejection of a random walk."

MIGUEL: How do you measure mean reversion in this literature?

MEI: With the variance ratio. If returns are independent, the variance of a ten-year return is ten times the variance of a one-year return, so the annualized variance is flat across horizons. If the annualized variance falls as the horizon grows, returns are mean reverting. The authors derive the annualized variance of terminal wealth for paths that survived, and it is always below the unconditional variance.

MIGUEL: By how much?

MEI: Here is the striking result. As the holding period grows, the annualized variance converges to a fraction of the true variance equal to four minus pi, over two. About zero point four three. And that limit does not depend on the volatility of the market or on how far the price started from the floor.

MIGUEL: Four minus pi over two. Why would pi be in a finance paper?

MEI: Because the surviving terminal price is a folded normal, and the variance of a folded normal has pi in it. The economics is that any surviving history will show substantial mean reversion if you look at a long enough horizon. The paper notes that Lo and MacKinlay and Poterba and Summers do not find ratios that low in the data.

MIGUEL: Which is interesting, because it means the real market looks less mean reverting than a pure survivor should.

MEI: There is a caveat on that in a minute. First they check robustness with a simulation, because the closed form needs zero drift and a fixed floor. Weekly returns, zero mean, twenty percent annual standard deviation, holding periods from four weeks to three hundred and twenty years, sixty thousand replications. Unconditional variance of terminal wealth, zero point zero four per year, flat as it should be. Then they throw away paths that hit a floor half a standard deviation or two standard deviations below the start.

MIGUEL: And?

MEI: Figure three. The simulated curves match the theory in Figure two. Then they add a ten percent expected return and let the floor be constant in real terms with two point three percent inflation. Now the long-run asymptote is the unconditional variance, but for holding periods under a hundred years the variance of terminal wealth is still well below it. Variance ratios less than one.

MIGUEL: And the third experiment?

MEI: Survival depends on the price relative to its previous maximum, the case where a crash closes the market. Same conclusion. Their summary: "At least part of the apparent mean reversion in long-period asset returns may be an artifact of survival." How big a part, they say, needs more information about how these markets actually fail.

MIGUEL: You promised a caveat.

MEI: The theory is about one long holding period, from the start of the sample to the end. Empirical studies instead slice the sample into overlapping shorter returns, and in that setting, their simulations show the variance ratio lands somewhere between zero point four three and one. Still below one, so still biased toward mean reversion, but less. And they note that other tools suffer too: the rescaled range statistic, the Fama and French long-horizon autocorrelations, and, from a companion paper by Goetzmann and Jorion, the Dickey-Fuller unit root test.

## Two side effects

MIGUEL: The paper has two more sections about event studies. Why are they in a paper about market survival?

MEI: Because the same conditioning appears at the firm level. First, the drift in prices after earnings announcements, documented by Ball and Brown in 1968. Think of a firm in financial distress as an at-the-money call option on its assets. Its chance of surviving the quarter rises with the size of a good earnings surprise. So among the firms that are still around after the announcement, the ones that were in trouble and got good news are over-represented, and they also earn more afterward, both because they are options and because they survived.

MIGUEL: So part of the post-earnings drift could be the earnings version of the market floor.

MEI: That is the claim, and they say whether it is big enough needs a careful reexamination of the evidence. Footnote twelve adds that the argument works even if no firm actually fails in the sample, because it runs on skewness, so it does not depend on which firms Compustat includes.

MIGUEL: And stock splits?

MEI: This one is almost a parlor trick. In the classic Fama, Fisher, Jensen and Roll study of 1969, prices rise steadily before the split. Many people read that as information leaking or insider trading. But a firm very rarely splits its stock after a price decline. So conditioning on a split means conditioning on the price being above its own past average. The authors show the expected path under that condition rises before the event, and with reasonable numbers, a market model R-squared of zero point one five, a ten percent mean market return and twenty percent volatility, Figure four reproduces the two-year run-up in the original study.

MIGUEL: So the run-up before the split is the selection, and the pop on the day is real news?

MEI: Exactly how they put it. The positive performance on the event date is real, because a split is good news. The pattern before it is where you should be careful. The same logic applies to the run-up before merger announcements, an old point by Mandelker. And there is a line I enjoy. Ross had earlier derived the path of a price conditional on reaching a maximum at a given date, and the paper concludes that "the perils of data snooping extend even to preliminary curiosity."

MIGUEL: Meaning the moment you pick a series because it looks interesting, you have already conditioned.

## Limits

MIGUEL: Time for the weak spots. What does the paper not do?

MEI: It does not measure the survival probability of the American market. The whole premium argument hangs on that number, and the authors admit "it is difficult to estimate the ex ante probability of survival for any given market." The fifty and eighty percent cases are illustrations.

MIGUEL: And the floor is a modeling choice.

MEI: Which they say openly. A fixed reservation price, a floor that grows with inflation, a drawdown from the maximum. They try three, and they call them "a few simple rules" rather than a theory of why markets close. A reader could propose a rule under which survival does something else.

MIGUEL: The mean reversion result is also about terminal wealth over one long period, which is what you just said empirical studies do not measure.

MEI: Right, and the paper's own simulation shows the bias shrinks when you use overlapping returns. Beyond that, remember what the paper does not claim. It does not say the true premium is zero. It says the measured premium overstates the premium an investor could have expected in advance, and by an amount that depends on how likely failure was. And the closing section is explicit: "These results are not intended to discourage the analysis of historical data."

MIGUEL: Then what are they intended to do?

MEI: To tell researchers what they should expect to find from survival alone, so that it can be separated from real economic phenomena. The last paragraph goes outside finance. Mandelbrot and Wallis found very long-term dependence in river levels and tree rings and concluded that the memory of geophysical data is infinite. Footnote fifteen points out that lakes and rivers disappear, forests vanish, and so do the humans who keep the records. The authors wonder, as a conjecture, whether the probability of falsely detecting long memory approaches one as the survival period goes to infinity.

MIGUEL: That is a very polite way to tell an entire literature it may be measuring its own survival.

MEI: And the last sentence of the paper: "Given that all econometricians are, to some extent, prisoners of history, perhaps we should seek to further our understanding of its constraints."

## Wrap-up: the recap

MEI: Recap time. Question: what happens to the statistics of stock returns when the only series you can study are the ones that never stopped trading?

MIGUEL: Method: model the log price as a random walk with a floor where the market dies, condition on never touching the floor, and derive the drift and variance of the surviving paths. Then check with sixty thousand simulated histories and apply the same idea to earnings announcements and stock splits.

MEI: Takeaway one: survivors drift upward even when the true drift is zero, and the push grows with volatility. With a four percent riskless rate, a fifty percent chance of long-run survival turns a true premium of zero into an observed premium of eight percent. An eighty percent chance turns a true premium of four into the same eight.

MIGUEL: Takeaway two: surviving series look mean reverting. The annualized variance of long-horizon returns falls toward forty-three percent of the truth, four minus pi over two, whatever the volatility or the distance from the floor.

MEI: Takeaway three: the same logic produces part of the drift after earnings surprises and all of the run-up before stock splits, which is selection, while the jump on the day is news.

MIGUEL: Conclusion: a century of American returns is the record of a market that won. Main limit: nobody knows the survival probability, and the floor is an assumption, so the paper tells you the direction of the bias and leaves the size open.

MEI: And the lesson for everyone with a portfolio: the United States is one draw from the urn. The premium you plan on should be smaller than the one you read about.

MIGUEL: My lesson: next time someone shows me a two-hundred-year chart going up and to the right, I'm going to ask who drew the other charts.

MEI: The ones that were drawn in Saint Petersburg and Shanghai and ended early. Thanks for listening, and go read Brown, Goetzmann and Ross 1995.

MIGUEL: Twenty pages, one floor, and the most comforting chart in finance, with a footnote attached. See you next time.

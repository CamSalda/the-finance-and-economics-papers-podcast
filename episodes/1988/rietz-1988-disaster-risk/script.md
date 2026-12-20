# The Finance and Economics Papers Podcast: The Missing State. Rietz (1988) and the Disaster Answer to the Equity Premium

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Rietz, T. A. (1988). The equity risk premium: A solution. *Journal of Monetary Economics*, 22(1), 117-131.
- **Read the paper:** https://doi.org/10.1016/0304-3932(88)90172-9
- **Topics:** Equity premium puzzle; rare disasters; consumption-based asset pricing; Lucas tree; risk aversion; Great Depression
- **Length:** 18 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, the paper that answered the most famous puzzle in finance with one extra row in a matrix. Thomas Rietz, "The equity risk premium: A solution," Journal of Monetary Economics, 1988. Fifteen pages, nine tables, no figures, and a title with no question mark.

MIGUEL: That sounds confident.

MEI: Here's the hook. In 1985 Mehra and Prescott showed that a standard model could not produce the six percent premium of stocks over bills, and they ended by saying that the model that eventually explains it will most likely be one that is not an Arrow-Debreu economy. Two years later a graduate student at Iowa wrote back. His line: "I believe that their conclusion is too drastic and that their puzzle can be solved." Keep their model exactly as it is, he said, and add one state of the world: a rare, depression-like crash.

MIGUEL: A crash that is in the model but never shows up in the data.

MEI: Which is the whole point. Equity owners demand a premium for the disasters that could have happened, and in the American sample they happened not to occur. Who is the author?

MEI: Thomas Rietz is listed at the University of Iowa. He wrote this as a doctoral student, the acknowledgments thank the Iowa PhD seminar of the fall of 1986, and his economics PhD is from December 1988. He then spent six years as an assistant professor at Northwestern's Kellogg school, went back to Iowa, and has held the Soumyo Sarkar Professorship in Finance there since 2015. Most of his later work is experimental, and he is one of the people behind the Iowa Electronic Markets, the prediction market where traders bet on elections.

MIGUEL: So a student paper in a top journal, with a one-word verdict on a puzzle two famous economists had just declared unsolvable.

MEI: With thanks to Charles Whiteman, Robert Forsythe and Charles Plosser. Let's see what one bad year can do.

## The puzzle, restated

MIGUEL: Remind me what Mehra and Prescott had built.

MEI: The simplest economy that still prices assets. One representative agent, one perishable consumption good, one tree that drops a random dividend every period. Two assets: a share in the tree, and a bond that pays one unit of the good next period. The agent has constant relative risk aversion, with a parameter alpha, and a discount factor beta. Consumption growth follows a Markov chain with a few states, so a good year makes the next year more or less likely to be good.

MIGUEL: And in equilibrium the agent eats the dividend and holds the whole tree.

MEI: Right, so prices are whatever makes that happen. Rietz spends three pages re-deriving their formulas: the price of equity is a multiple of consumption, the multiple solves a small linear system, and from it you get the expected return on equity, the riskless rate, and the premium as the difference.

MIGUEL: What numbers did Mehra and Prescott feed in?

MEI: United States data from 1889 to 1978. Average gross consumption growth 1.018, standard deviation 0.036, first-order autocorrelation minus 0.14. On the asset side, the average real riskless return was 0.80 percent and the average real equity return 6.98, so a premium of 6.18 percent with a standard error of 1.76.

MIGUEL: And the model gave them?

MEI: With two states, the largest premium consistent with a riskless rate between zero and four percent was 0.35 percent. Stretching the parameters got it to 0.39. Making equity a leveraged claim that receives only a tenth of the dividend added 0.1. Four states, again 0.35 to 0.39. Observed, 6.18. That gap is the puzzle.

## The missing state

MIGUEL: So what does Rietz change?

MEI: He notices what their specifications have in common. Growth is symmetric around its mean. In the two-state version times are either good or poor, with equity returns slightly above or below average. In the four-state version there is good, poor and average, with average twice as likely. Nothing in there is ever terrible.

MIGUEL: And in the data?

MEI: His sentence: "we also observe rare bad times or crashes, when consumption falls drastically and equity returns are far below average." So he keeps the two normal states, one a bit above the mean growth rate and one a bit below, and adds a third, where gross growth is a fraction psi of normal. Psi small means consumption collapses.

MIGUEL: How does the economy move between them?

MEI: Through a three-by-three transition matrix, equation seventeen. From either normal state you stay in a normal state with probability one minus eta, and you crash with probability eta. From the crash state you go back to one of the two normal states with equal probability. The bottom-right entry is zero: a crash never follows a crash.

MIGUEL: Why not? Depressions last more than a year.

MEI: Footnote six answers you. Setting that entry to zero means consumption can take a long time to recover, but its growth rate returns to normal immediately, which he calls "more plausible than consumption returning immediately" and "still unrealistic." Allowing repeated crash years would make equity riskier and let him explain the premium with lower risk aversion and lower crash probabilities. So the assumption works against his result.

MIGUEL: And the level never comes back?

MEI: Growth is multiplicative, so a crash shifts every future consumption level down for good. Footnote seven works out how many average growth years it takes to climb back to the old path in his three examples: 38, 16 and 255.

MIGUEL: Two hundred and fifty-five years.

MEI: Hold that for example three. From the transition matrix he gets the long-run probabilities and the first three moments of consumption growth in closed form. Then comes the estimation trick. He fixes the crash probability eta and the crash size, and solves the moment equations backwards for the normal growth rate, the spread between the two normal states and the persistence, so that the three-state process reproduces Mehra and Prescott's sample mean, variance and autocorrelation.

MIGUEL: So the data are matched by construction, and the only free choices are how likely and how deep the crash is.

MEI: Plus the preference parameters. For each configuration he computes the premium and the riskless rate, and runs a grid search under their constraints: crash probability between one in ten thousand and twenty percent, risk aversion between zero and ten, discount factor between zero and one, riskless return between zero and three percent, and the model's discounted sum must converge. He reports two things: the largest premium attainable at each crash probability, and the parameter sets that put the premium between five and seven percent.

## Three sizes of disaster

MIGUEL: Let's go through the examples. How bad is the first crash?

MEI: Output falls to one half of its normal expected value in a single year. Footnote nine puts that in perspective: real per capita industrial production fell to 52 percent of its 1929 value between 1929 and 1932 and did not surpass 1929 until 1940. So the first example compresses the first three years of the Great Depression into one.

MIGUEL: And with that crash on the table?

MEI: Table one. At a crash probability of one in ten thousand, with risk aversion ten, the maximum premium is 7.25 percent. Already above the data. At one in a thousand, 40.7 percent. At four in a thousand, over a hundred.

MIGUEL: So the question flips. It's no longer whether the model can produce a premium, it's how little risk aversion you can get away with.

MEI: Which is table two. For each crash probability, the risk aversion range that gives a premium between five and seven percent with a riskless rate under three. At one in a thousand, alpha between 6.35 and 6.85. At four in a thousand, between 4.70 and 5.15. His sentence: "a risk aversion parameter as low as 4.7 can lead to both a reasonable risk premium and a reasonable risk-free return." And the pattern he repeats after every example: the risk aversion needed falls as the probability of a crash rises.

MIGUEL: Give me one full row that looks like the actual economy.

MEI: Table three. Crash probability one in a thousand, risk aversion 6.75, discount factor 0.993. Riskless return 0.88 percent, premium 6.34. Compare with the data, 0.80 and 6.18.

MIGUEL: Example two?

MEI: A milder crash. Output falls to three quarters of its previous value. Footnote nine again: real per capita consumption fell to 78 percent of its 1929 level by 1933 and recovered in 1939. So this is the Depression as consumption experienced it, in one year.

MIGUEL: Less severe, so presumably it needs to be more frequent.

MEI: A lot more. Table four is the sobering one. For crash probabilities up to seven in a thousand, the maximum premium is about 0.23 to 0.27 percent, with risk aversion 1.75. That is Mehra and Prescott's puzzle, intact. The model only reaches the data once the probability passes eight in a thousand, and then it needs risk aversion near ten. The row closest to the economy, in table six, has a crash probability of 1.4 percent a year, alpha 8.85, beta 0.999, riskless 0.84, premium 6.49.

MIGUEL: So a Depression-sized drop in consumption about once every seventy years, and an agent at the edge of the allowed risk aversion.

MEI: And then example three, which he calls "an unprecedented, but conceivable crash." All output is lost except its normal net growth. If normal growth is around two percent, consumption falls to about two percent of what it was.

MIGUEL: That's the 255-year recovery.

MEI: Yes. Because it is so extreme, the data only tolerate probabilities up to one in a thousand; above that, the moment equations have no real solution. But within that range, table nine shows risk aversion between one and one point six doing the job. One row: probability one in a thousand, alpha 1.05, beta 0.950, riskless 0.86 percent, premium 6.38. His words: "risk aversion parameters as low as 1 can explain both the high risk premium and low risk-free returns."

MIGUEL: Log utility, basically, plus the fear of losing almost everything once a millennium.

## Why it works

MIGUEL: Let me make sure I have the logic. The crash never happened between 1889 and 1978. How can it explain returns in a sample where it's absent?

MEI: Because prices are set in advance, by what might happen. The introduction says it in two sentences: "Risk-averse equity owners demand a high return to compensate for the extreme losses they may incur during an unlikely, but severe, market crash. To the extent that equity returns have been high with no crashes, equity owners have been compensated for the crashes that happened not to occur."

MIGUEL: And how surprising is it that a one-in-a-thousand event stayed away for ninety years?

MEI: Our arithmetic, not the paper's: the chance of seeing at least one such crash in ninety years is one minus 0.999 to the ninetieth power, about nine percent. So nine times out of ten you would see exactly what Mehra and Prescott saw, a calm sample and a large premium.

MIGUEL: Why does a crash hurt so much more than ordinary bad years in this model?

MEI: Two reasons that reinforce each other. Marginal utility explodes when consumption collapses, so a dollar in the crash state is worth enormously more than a dollar in a normal year. And the bond pays that dollar while the tree does not; the dividend falls with consumption. So the bond is insurance against the one state that matters, which pushes its price up and its return down, while equity is the asset that fails exactly when you need it, which pushes its required return up. Low riskless rate and high premium, together, from the same state.

MIGUEL: That's why the discount factor stays near one in the good rows. He doesn't need impatience to get a low riskless rate.

MEI: Exactly. In table three the betas are 0.993 to 0.999. The crash state does the work that Mehra and Prescott could not get from risk aversion alone.

## Limits

MIGUEL: Time for the other side. What does the paper not settle?

MEI: Start with what is assumed rather than estimated. The crash probability and the crash size are chosen, and then the rest of the process is fitted around them. The paper is honest about this: the examples were "chosen so that" the moment equations "can be inverted easily." Nothing in the data pins down whether the true eta is one in ten thousand or one in a hundred.

MIGUEL: And the three examples show the trade-off clearly. A gentle crash needs to be frequent and needs risk aversion near ten. A catastrophic one can be rare and work with log utility.

MEI: Which means the title's confidence rests on a disaster that is either as bad as the Depression in a single year, or far worse. Second, footnote three. The whole exercise takes Treasury bills as riskless. Rietz notes the government did not default in the sample, and cites Fama on inflation risk being small, but adds that if default were possible the true premium would be greater than 6.18 percent, and the main results would still hold.

MIGUEL: What about the structure of the crash itself?

MEI: Footnote five says he tried two-state versions, normal plus crash, and rejected them because they leave no variance in normal growth. Footnote six, as we said, admits that a single-year crash with instant return to normal growth is unrealistic. And example three is "unprecedented," his word.

MIGUEL: Did Mehra and Prescott answer?

MEI: They did, in the same issue of the journal, with a four-page reply titled "The equity risk premium: A solution?", question mark included, asking which historical events fit the description. That exchange started a debate that ran for decades, and the paper you are listening to is its first move. For our purposes the point stands: within the model Mehra and Prescott themselves built, one rare catastrophic state is enough to produce their numbers with modest risk aversion.

MIGUEL: And the paper's own closing claim?

MEI: Measured. "This specification does not alter the attractive features of their model." Still a finite-state Lucas economy, still a competitive equilibrium, "no frictions and no closed markets." And the final condition: it works "provided the crash is plausibly severe and not too improbable."

## Wrap-up: the recap

MEI: Recap time. Question: can Mehra and Prescott's own model produce a six percent equity premium and a one percent riskless rate if you add the possibility of a rare, severe crash?

MIGUEL: Method: keep the Lucas tree, power utility and Markov growth, add a third state where consumption falls drastically, reached with a small probability each year and never twice in a row. Fix the crash probability and size, back out the normal-state parameters from the 1889 to 1978 moments, and grid-search risk aversion and the discount factor for premia between five and seven percent with riskless rates under three.

MEI: Takeaway one: with output halving in one crash year, like the first three years of the Great Depression, a probability of one in a thousand and risk aversion of 6.75 give a riskless rate of 0.88 and a premium of 6.34 percent, against 0.80 and 6.18 in the data.

MIGUEL: Takeaway two: severity and probability trade off. A fall to three quarters needs a crash about every seventy years and risk aversion near ten. A near-total collapse once in a thousand years works with risk aversion of one.

MEI: Takeaway three: the mechanism is the bond paying off in the one state where marginal utility explodes, so the riskless rate is low and equity, which fails in that state, must pay a premium. Equity holders are paid for crashes that did not happen.

MIGUEL: Conclusion: the puzzle has a solution inside the Arrow-Debreu paradigm. Main limit: the crash probability and size are assumed, and the crash that does the job with modest risk aversion is as bad as the Depression in a single year, or worse.

MEI: And the lesson for everyone with a portfolio: the premium you earn in calm decades is partly a payment for the decade that didn't come. Don't assume it was free.

MIGUEL: My lesson: ninety years without a catastrophe is evidence of luck as much as of safety. I'm going to stop calling the premium a puzzle and start calling it an insurance premium.

MEI: Payable to you, until the claim arrives. Thanks for listening, and go read Rietz 1988.

MIGUEL: Fifteen pages, one extra state, and the most expensive year that never happened. See you next time.

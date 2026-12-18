# The Finance and Economics Papers Podcast: Two Dials. Epstein and Zin (1989) and Recursive Utility

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Epstein, L. G., & Zin, S. E. (1989). Substitution, risk aversion, and the temporal behavior of consumption and asset returns: A theoretical framework. *Econometrica*, 57(4), 937-969.
- **Read the paper:** https://doi.org/10.2307/1913778
- **Topics:** Asset pricing; recursive utility; intertemporal substitution; risk aversion; non-expected utility; consumption-based asset pricing
- **Length:** 26 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, the paper behind a name you hear in every asset pricing seminar. Larry Epstein and Stanley Zin, "Substitution, risk aversion, and the temporal behavior of consumption and asset returns: A theoretical framework," Econometrica, July 1989. Thirty-three pages, four appendices, and the birth certificate of Epstein-Zin preferences.

MIGUEL: Preferences with a surname. That's how you know they made it.

MEI: Here's the hook. The standard model of a consumer uses one number for two completely different attitudes. How much you hate a coin flip, that's risk aversion. And how much you hate an uneven consumption path over time, that's intertemporal substitution. In the textbook model the second is forced to be exactly one over the first. One knob, two jobs.

MIGUEL: Like a thermostat where the same dial sets the temperature and the humidity.

MEI: Exactly that. Epstein and Zin build a utility function with two dials, prove it exists, and show what it does to asset prices. The punchline: the risk of an asset depends on how it moves with consumption and with the stock market at the same time.

MIGUEL: Who are the authors?

MEI: Larry Epstein was at the University of Toronto. He got his PhD at the University of British Columbia in 1977, later moved to Rochester and Boston University, and since 2021 he's at McGill. Stanley Zin was at Carnegie Mellon's business school, where he'd arrived in 1988, fresh from his own Toronto PhD. Since 2009 he's a professor at NYU Stern.

MIGUEL: Toronto to Toronto. So this is a thesis that grew up.

MEI: The reference list includes Zin's 1987 Toronto dissertation, so yes, plausibly. And a story. The manuscript reached Econometrica in July 1987 and the final version in September 1988. Footnote five notes that Philippe Weil, at Harvard, had independently proposed similar functional forms in 1987. That's why you'll also hear "Epstein-Zin-Weil." And in 1994 the Econometric Society gave this very paper the Frisch Medal, its prize for the best applied paper in the journal.

MIGUEL: A theory paper winning the applied prize. I love it when the categories panic.

MEI: Let's start with the problem.

## The problem

MEI: The workhorse of consumption-based asset pricing in the 1980s was a representative agent with time-additive expected utility and a power function. In that model, one parameter does everything. The authors say it plainly: the elasticity of substitution and the risk aversion parameter are reciprocals of one another.

MIGUEL: Define both, slowly.

MEI: Risk aversion is about a gamble at one point in time. Would you pay to avoid a fair coin flip over your dinner? Intertemporal substitution is about time, with no risk at all. If the interest rate goes up, how willing are you to eat less today to eat more next year? High elasticity means you happily shift. Low elasticity means you want a smooth path and you barely budge.

MIGUEL: And those are logically unrelated. I can hate coin flips and still not care whether I eat more on Mondays or Fridays.

MEI: That person doesn't exist in the standard model. And the standard model was failing. The paper cites Hansen and Singleton in 1983 and Mehra and Prescott in 1985 as the empirical rejections. Grossman and Shiller, Hall, and Zin himself had suggested the fix was to loosen this one restriction.

MIGUEL: So why didn't they just do it?

MEI: Some tried. Hall in 1985 and Zin in 1987 used a specification from Selden, 1978, called ordinal certainty equivalent preferences. It separates the two attitudes. But Epstein and Zin point out those preferences are intertemporally inconsistent.

MIGUEL: Meaning?

MEI: Meaning the plan you make today is not the plan you'll want to follow tomorrow. In their words, those equations apply only to "a naive consumer who continually ignores the fact that plans formulated at any given time will generally not be carried out in the future."

MIGUEL: So that's the Monday gym membership consumer.

MEI: Exactly. Every Monday a new plan, never the old one. The authors want both things: separate dials, and a consumer who sticks to the plan. That's the first motivation. The second is a different literature entirely: non-expected utility.

MIGUEL: The Allais paradox people.

MEI: Those. Machina, Dekel, Yaari, Chew. In lab experiments people systematically violate the independence axiom of expected utility, and these theories can explain that. But they were all built for a single moment in time, with no dynamics. Epstein and Zin want to drop them into a model with many periods, and see what they imply for asset returns.

MIGUEL: So one paper, two ambitions. Separate risk from time, and bring the behavioral stuff into asset pricing.

MEI: And they make a bet about the second one. They say they hope "this pair of papers," meaning this one and its empirical companion, "will convince skeptical readers that some of the recently formulated non-expected utility theories have empirical content."

## The setup

MEI: Let's build it. Start with the deterministic world, no uncertainty. Koopmans, in 1960, wrote utility recursively: utility today is some function of consumption today and utility from tomorrow onward. That function is called an aggregator.

MIGUEL: Like a recipe. Today's utility equals today's meal, mixed with the utility of the whole future.

MEI: Now add uncertainty. Tomorrow's utility is random. Epstein and Zin do something very natural: first compress that random future utility into one number, a certainty equivalent, and then feed it into the aggregator.

MIGUEL: Certainty equivalent. The sure amount I'd accept instead of the gamble.

MEI: Right. So the recursive equation, which the paper calls "the cornerstone of our analysis," says: today's utility equals the aggregator of today's consumption and the certainty equivalent of tomorrow's random utility. Two pieces. The aggregator handles time. The certainty equivalent handles risk.

MIGUEL: Two dials, one on each piece.

MEI: And here's a free gift from the structure: because tomorrow's utility is computed by the same rule tomorrow, the preferences are automatically intertemporally consistent and stationary. No more gym membership problem.

MIGUEL: What do the two pieces look like?

MEI: The aggregator is a constant elasticity of substitution form. Consumption to a power rho, plus a discount factor beta times the certainty equivalent to the same power rho, all raised to one over rho. Rho is less than one and not zero. On a riskless path this is just the usual CES utility, with elasticity of substitution equal to one over one minus rho. So rho is the time dial.

MIGUEL: And the risk dial?

MEI: The certainty equivalent, which they call mu. They allow a broad class, but three cases matter. Class one: mu is a power mean with the same exponent rho. Then you recover ordinary expected utility, and the two dials are welded together again.

MIGUEL: That's the old thermostat.

MEI: Class two: mu is a power mean with a different exponent, alpha. Alpha is the risk dial. This is the infinite-horizon version of Kreps and Porteus from 1978, and it's what everyone now calls Epstein-Zin preferences. Set alpha equal to rho and you're back to class one.

MIGUEL: And class three?

MEI: Class three drops expected utility altogether. The certainty equivalent is defined implicitly, by an equation from Chew and Dekel, and it can explain the Allais paradox. Why bother? Because in class two, the Kreps-Porteus case, a gamble over wealth that resolves all at once is still ranked by expected utility. And the lab evidence against expected utility comes precisely from such gambles. So if you want a model that matches both the market and the lab, you need class three.

MIGUEL: What does class three look like, concretely?

MEI: Once you impose homogeneity, so that scaling the gamble scales the certainty equivalent, the whole thing is pinned down by one function, phi, of the ratio of the outcome to the certainty equivalent. The expected value of phi of that ratio must equal zero. If phi is a power function you're back in class two. The form they single out for empirical work adds one extra term: a power term plus a parameter a times the ratio minus one.

MIGUEL: And that one extra parameter buys the Allais paradox?

MEI: Machina had argued that explaining Allais and related puzzles needs a property he called Hypothesis II. In this setup that property is equivalent to a simple condition on phi, and it holds whenever a is positive. So one sign restriction on one new parameter connects the lab evidence to the asset pricing model. That's the bridge they're building.

MIGUEL: Can I check one thing. Does this utility function even exist? With an infinite horizon, you're defining utility in terms of itself forever.

MEI: Good question, and it's a third of the paper. Theorem 3.1 proves existence. With rho positive you need the discount factor times the consumption growth bound to the power rho to be less than one. With rho negative it works on an even bigger domain. The standard tool, a contraction mapping, needs bounded utility, and this aggregator is unbounded. So they borrow a weighted contraction theorem from Boyd, and where even that fails they use a monotone convergence argument.

MIGUEL: And there's a whole section about trees.

MEI: Section two. To talk about when uncertainty resolves, you need a space of temporal lotteries: infinite probability trees over consumption paths. Kreps and Porteus built that for a finite horizon. Epstein and Zin extend it to infinity by collapsing the tree beyond each date and taking the limit. Footnote two admits that Mertens and Zamir had built a very similar object in 1985, for beliefs in Bayesian games.

MIGUEL: Game theorists and finance people building the same ladder from opposite sides.

MEI: The paper itself says readers anxious to move on may skip to section three. We'll take the advice.

## The mechanics

MEI: Section four is where they earn the title. First claim: rho measures substitution. That's immediate from the riskless case. Second claim: mu measures risk aversion. They define it carefully. Take two consumers with the same aggregator. For any lottery, find the constant consumption path each one considers equivalent. The consumer who needs a lower constant path is more risk averse. And they show that happens exactly when that consumer's certainty equivalent is lower.

MIGUEL: So the one who shaves more off the gamble is the more scared one. Makes sense.

MEI: In the Kreps-Porteus class that means a smaller alpha is more risk averse. The least risk averse possible consumer has mu equal to the expected value, and that consumer behaves risk neutrally in portfolio choice. And here's the line that matters: in their words, "'low' or 'moderate' risk aversion can coexist with a small elasticity of substitution, which is impossible in the expected utility specification."

MIGUEL: Translate.

MEI: You can finally be the person who shrugs at a coin flip but refuses to move dinner from Friday to Monday.

MIGUEL: Why couldn't the expected utility people get there by just bending the utility function? Make it more concave?

MEI: They try that for you. Kihlstrom and Mirman's classic approach to risk aversion with many goods: apply a concave transformation to the whole lifetime utility. In a static world it works. In a temporal world it breaks. When that consumer gets to date T, her ranking of the remaining future depends on what she consumed in the past.

MIGUEL: Habits? That doesn't sound crazy.

MEI: The form is what's crazy. The dependence on past consumption gets stronger the further back you go. Consumption twenty years ago affects your risk premium today more than consumption last year. They call it implausible. The only escape is an exponential transformation, and that gives you tastes that change over time and a time-inconsistent consumer again. Footnote eight points out that Hall's 1981 specification has exactly these problems.

MIGUEL: So the recursive route isn't just elegant, it's the only one that doesn't create new monsters.

MEI: Now the strange part of the paper, which the authors face head on. These preferences generally care about when uncertainty resolves, even if nothing you do depends on the information.

MIGUEL: Wait. If I can't act on the information, why would I care whether I learn the lottery result today or next year?

MEI: The expected utility answer is that you wouldn't. And indeed they show a recursive utility is indifferent to timing if and only if it's expected utility. In the Kreps-Porteus class, early resolution is preferred exactly when alpha is less than rho.

MIGUEL: And they're fine with that?

MEI: They give three defenses. One: it is, quote, "perfectly 'rational' to care about the way in which consumption uncertainty resolves over time." Two: let the data speak, since it can be tested. Three, and this is the sharp one: if you insist on both indifference to timing and intertemporal consistency, you are forced back into expected utility. Something has to give, and given the empirical failures, they'd rather give up timing indifference.

MIGUEL: Pick your poison. Time-inconsistent, or caring about when the envelope opens.

MIGUEL: Does the Chew-Dekel class care about timing too?

MEI: In a weaker way. They define quasi-timing indifference: you don't care when the envelope opens if the two possible futures inside it are themselves indifferent to you. And they show that property characterizes the Chew-Dekel class within recursive utility. So each of the three classes has its own signature attitude to timing. Full indifference, expected utility. Quasi-indifference, Chew-Dekel. Neither, Kreps-Porteus in general.

MIGUEL: Any fine print on the dials themselves?

MEI: Yes, and they're honest about it. In the Kreps-Porteus class, turning down alpha both raises risk aversion and can flip you from preferring late resolution to preferring early. So the timing attitude is, in their words, "intertwined with both substitutability and risk aversion." They suspect that's a fact about preferences rather than a flaw in the framework. And they write, I love this, "we do not apologize" for focusing on these subclasses.

MIGUEL: Noted. Now, how do we get from utility functions to prices?

MEI: Section five. A consumer with recursive utility faces K assets with random gross returns, a stationary process, some signal about the future, and wealth that evolves as what you didn't eat times your portfolio return. No labor income, footnote nine, because they need everything to scale with wealth.

MIGUEL: Homotheticity.

MEI: Homotheticity. Theorem 5.1 says an optimum exists, and it's a stationary plan: consume a fixed share of wealth that depends only on the information, and hold portfolio weights that depend only on the information. Then two beautiful things fall out. First, the value function is linear in wealth. Second, portfolio separation: the portfolio problem is to maximize the certainty equivalent of next period's value of wealth, and it doesn't involve the consumption choice at all.

MIGUEL: So I pick my portfolio as if I were maximizing mu over wealth gambles, and I pick my consumption share separately.

MEI: And this is where they cash in a promise from section four. Suppose returns are independent over time and there's no signal. Then the portfolio problem is literally a one-shot problem: maximize mu of the portfolio return. A consumer whose mu is the expected value is risk neutral in that problem. So mu really is the risk attitude, in behavior, not just by definition.

MIGUEL: Good. And the consumption share?

MEI: Here's the trick that makes the whole thing observable. The coefficient on wealth in the value function turns out to be a power of the consumption-to-wealth ratio. So the unknown value of the future, which you can never measure, can be replaced by something you can: how much of wealth gets consumed. Substitute that back in, and the Euler equation is written entirely in terms of consumption growth and the return on the market portfolio. Two observable series.

MIGUEL: So the continuation utility never has to be estimated. It gets swapped for the consumption-wealth ratio, and then the consumption-wealth ratio gets swapped for the market return.

MEI: That's the step that makes the theory testable, and the paper says their companion piece does exactly that with existing econometric tools.

MIGUEL: Euler equation. Remind me.

MEI: The first-order condition for optimal saving. It says the expected value of a pricing kernel times any asset's gross return equals one. The kernel is the marginal rate of substitution between today and tomorrow. In the old model the kernel is just discounted consumption growth to a power.

## The punchline

MEI: Section six. Assume everyone is this consumer, so the Euler equation holds in equilibrium with aggregate consumption. In the Kreps-Porteus case the kernel is a product of two factors. Consumption growth raised to alpha times rho minus one, over rho. And the market return raised to alpha minus rho, over rho. Times a discount factor.

MIGUEL: So the kernel is the old consumption kernel times a power of the market return.

MEI: That's the whole paper in one sentence. And look at the special cases. Set alpha equal to rho: the market exponent is zero, the market drops out, and you get exactly the Hansen-Singleton expected utility Euler equation, the consumption CAPM.

MIGUEL: And the other way?

MEI: Set alpha to zero, which is logarithmic risk preferences: the consumption exponent is zero, consumption drops out, and only the market return matters. That's the static CAPM. Rho equal to one, infinite substitution, does the same job from the other side, though formally that case is outside the theorems because it rules out an interior consumption choice.

MIGUEL: And rho equal to zero? That's the log case for time.

MEI: Footnote eleven. With rho at zero the within-period utility is logarithmic, and then both models hold at once: the market-only Euler equation and the consumption-only Euler equation are both true. The point of alpha equal to zero is different: there only the market return matters. And they note that they got a CAPM without restricting the elasticity of substitution at all, which earlier attempts couldn't do.

MIGUEL: Hold on. The CAPM, the Sharpe-Lintner model, is nested in a consumption model from 1989?

MEI: Both the CAPM and the consumption CAPM are special cases, at opposite ends of the two dials. In between, an asset's expected excess return equals minus the covariance of its return with this kernel, divided by the kernel's mean. Systematic risk is covariance with consumption growth and with the market, jointly. The abstract says it: "in each of the existing models only one of these factors plays a role."

MIGUEL: Why does the market return show up at all? Intuitively.

MEI: Because the consumer cares about continuation utility, not just next period's consumption, and with a two-dial consumer the value of the future is not fully summarized by consumption growth. The return on total wealth carries information about how the future looks. When alpha equals rho that extra information is priced at zero. Otherwise it isn't.

MIGUEL: Any numbers?

MEI: None. This is the theoretical framework. The paper says the empirical work is in a companion piece, which came out in 1991 in the Journal of Political Economy. Here the closest thing to a number is a sign result on a one-period bond.

MIGUEL: Go on.

MEI: The bond price is the expectation of the kernel. Fix the distributions of consumption growth and the market return, and ask what happens as they become more correlated. If the two exponents have the same sign, which happens when alpha is between zero and rho, or when rho is between alpha and zero, the bond price rises with the correlation. Otherwise it falls.

MIGUEL: So whether a safer bond gets more expensive when the economy and the stock market move together depends on which dial is bigger.

MEI: And that's exactly the kind of comparative static you couldn't even ask in the old model, because there's only one dial to compare.

MIGUEL: Do they close the general equilibrium? Lucas tree, prices determined?

MEI: No. They write down the pricing formula: price equals the expected discounted sum of dividends, where the discount factors involve both consumption and market returns. But existence and uniqueness of equilibrium prices in a Lucas economy is left to a separate paper. Lucas's contraction techniques won't work here, for the same reason they didn't work in Theorem 3.1.

## Limits

MIGUEL: What would a referee say? And there were three.

MEI: Three referees, thanked in footnote one, along with Chew Soo Hong, Roger Farmer and Angelo Melino. The first limit is the one we just saw: no equilibrium, only equilibrium relations. Second: no empirics. Every claim about what alpha and rho actually are is deferred to the companion paper.

MIGUEL: Third?

MEI: The timing issue. They can characterize early versus late resolution only in the Kreps-Porteus class. For the general case, they say, "we have not found a characterization." And they concede the three attitudes, risk, substitution, timing, don't separate cleanly.

MIGUEL: And the aggregator?

MEI: They picked the CES form for convenience, and in the conclusion they say it "would clearly be desirable to generalize to a larger class." Also, no labor income, which they flag themselves.

MIGUEL: What came after?

MEI: In their own conclusion they list the directions: recursive dynamic general equilibrium, clearer comparative statics in Lucas's model, and the distribution of wealth across people with different risk aversion. Beyond the paper, the two-factor kernel with consumption and the market return became the standard tool for separating the two attitudes, and the preferences themselves are the starting point of a large part of asset pricing written since. Weil's own 1989 paper used them to show they don't by themselves fix the equity premium puzzle. The tool outlived the first hope for it.

## Wrap-up: the recap

MEI: Recap time. Question: can you build intertemporal preferences where risk aversion and intertemporal substitution are separate dials, the consumer stays time-consistent, and asset prices follow?

MIGUEL: Method: pure theory. A recursive utility function, today's utility equals an aggregator of today's consumption and the certainty equivalent of tomorrow's random utility, with a CES aggregator for time and a general certainty equivalent for risk. Existence theorems for the utility and for the optimal plan, then Euler equations for a representative agent.

MEI: Takeaway one: with a power-mean certainty equivalent with exponent alpha, alpha is risk aversion and rho is substitution, and they're free. Moderate risk aversion with low substitution, impossible under expected utility, becomes possible.

MIGUEL: Takeaway two: the pricing kernel is consumption growth to a power times the market return to a power. Alpha equal to rho gives the consumption CAPM, alpha equal to zero gives the static CAPM, and in general systematic risk is covariance with both.

MEI: Takeaway three: the price is that these preferences care about when uncertainty resolves, early when alpha is below rho. The authors argue that's rational, testable, and unavoidable if you want consistency without expected utility.

MIGUEL: Conclusion: the framework disentangles the two attitudes, brings non-expected utility into dynamics, and produces testable restrictions. Main limit: no general equilibrium and no estimates, those come in the companion paper.

MEI: And the lesson: when one parameter is doing two jobs, the fix isn't a better estimate. It's a second parameter, and a proof that the model still makes sense with it.

MIGUEL: My lesson: I'm risk averse about the exam but perfectly happy to shift all my studying to the night before. Finally, a utility function that believes me.

MEI: That's not substitution, that's procrastination. Thanks for listening, and go read Epstein and Zin 1989.

MIGUEL: Thirty-three pages, two dials, zero apologies. See you next time.

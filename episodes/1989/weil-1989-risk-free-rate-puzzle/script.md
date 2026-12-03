# The Finance and Economics Papers Podcast: Two Puzzles for the Price of One. Weil (1989) and the Risk-Free Rate Puzzle

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Weil, P. (1989). The equity premium puzzle and the risk-free rate puzzle. *Journal of Monetary Economics*, 24(3), 401-421.
- **Read the paper:** https://doi.org/10.1016/0304-3932(89)90028-7
- **Topics:** Asset pricing; equity premium puzzle; risk-free rate puzzle; recursive utility; consumption-based asset pricing
- **Length:** 26 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, a short paper that doubled a puzzle. Philippe Weil, "The equity premium puzzle and the risk-free rate puzzle," Journal of Monetary Economics, 1989. Seventeen pages, and the second half of the title did not exist before it.

MIGUEL: A paper that invents a new puzzle instead of solving one. Bold career move.

MEI: Here's the hook. Mehra and Prescott's model matched the six point two percent premium of stocks over safe debt only with risk aversion around forty or fifty, and then predicted an absurd interest rate. By 1988 everyone had the same fix in mind. The standard model uses one number for two attitudes: how much you dislike risk, and how much you dislike shifting consumption over time. Give each its own dial, and you should match both the premium and the safe rate.

MIGUEL: Two targets, two dials. Should work.

MEI: Weil builds the model with two dials and turns them. The premium puzzle survives intact. And a second puzzle appears: consumption grew one point eight percent a year, people seem very reluctant to move consumption across time, so why would they accept a safe return of zero point seven five percent?

MIGUEL: Who is the author?

MEI: Philippe Weil was at Harvard, where he had finished his PhD in 1985 with Jeffrey Sachs as advisor, according to the Mathematics Genealogy Project. He later moved to the Université Libre de Bruxelles, where he is still a professor of economics. In between he was dean of the graduate school at Sciences Po from 2007 to 2010 and president of the OFCE, the French economic observatory, from 2011 to 2013. He also heads the CEPR committee that dates euro area recessions.

MIGUEL: So the man who found a puzzle in the interest rate now decides when Europe is in a recession.

MEI: Fitting. Now the story. The paper reached the journal in August 1988, after the NBER Summer Institute that July. Weil thanks Roger Farmer and Rajnish Mehra, co-author of the very puzzle he tests. The preferences were developed independently, at the same time, by Larry Epstein and Stanley Zin and by Weil himself. Today they're called Epstein-Zin-Weil preferences.

MIGUEL: Third name on the brand. Not bad for someone who then showed they don't solve the puzzle.

MEI: Let's start with the dilemma.

## The problem

MEI: Mehra and Prescott's benchmark. From 1889 to 1978, the real return on safe short-term debt averaged zero point seven five percent a year. Equity returned six point nine five percent. The gap, six point two percent, is the equity premium. Their model is a representative consumer who eats the fruit from a tree, with power utility and one parameter: the coefficient of relative risk aversion.

MIGUEL: And one parameter means one dial.

MEI: In power utility that one dial does two jobs. It sets how much you dislike a gamble today, risk aversion. And it sets how much you dislike an uneven consumption path over time, because the elasticity of intertemporal substitution is forced to be one over risk aversion.

MIGUEL: Elasticity of intertemporal substitution. Say it like I'm five.

MEI: Suppose the interest rate rises by one percent. How much more will you save, cutting consumption today for more tomorrow? If a lot, your elasticity is high. If you insist on a smooth path and barely react, it's low. That's a question about time. Risk aversion is a question about a coin flip. Logically the two have nothing to do with each other, and the standard model chains them together.

MIGUEL: Give me a person the old model can't describe.

MEI: Someone who shrugs at a coin flip for a hundred dollars but refuses to cut this year's consumption whatever the interest rate. Moderate risk aversion, very low elasticity of substitution. Power utility has no room for that person, and Weil's footnote 2 says most of the available evidence suggests that's exactly who we are. He lists it as the first unpleasant side effect of the old restriction.

MIGUEL: And Weil says the chain is the problem?

MEI: It's the dilemma Weil describes on page 409. Crank risk aversion up to forty or fifty and the model matches the premium. But then the elasticity of intertemporal substitution is one fortieth, people hate uneven consumption paths, and since consumption grows every year, you have to pay them a huge interest rate to accept that growth. The model predicts an extremely high safe rate. Turn risk aversion down and the safe rate looks fine, but the premium collapses.

MIGUEL: So the fix writes itself. Separate the two. Set risk aversion high for the premium, and the elasticity moderate for the interest rate.

MEI: That's exactly the reasoning Weil lays out, and he calls it correct. He also gives three reasons to like the new preferences, on pages 401 and 402. First, the restriction linking the two attitudes has no theoretical rationale. Second, the data seem to reject it, in work by Epstein and Zin and in Weil's own paper with Alberto Giovannini. Third, they're very simple to work with. And there's a footnote about a problem raised by Robert Hall: when you regress consumption growth on interest rates, you can't tell whether you're estimating risk aversion or substitution, because the model says they're the same number.

MIGUEL: So the paper is the test of the obvious fix.

MEI: In its own words, the test "to which this study submits" the new preferences is the Mehra-Prescott one. Can a calibrated economy with plausible parameters replicate a safe rate of zero point seven five and a premium of six point two? Intuition says the extra degree of freedom should help. The answer is no.

MIGUEL: Spoiler.

MEI: Weil spoils it himself on page 402. He asks whether all the puzzles we had blamed on incomplete markets or liquidity constraints were really just misspecified preferences, and answers: "It would be surprising that the answer to these purposefully provocative questions be positive, and indeed it is not."

## The setup: two dials in a tree economy

MEI: The economy is Lucas's tree, written in Mehra and Prescott's notation on purpose. One perishable good, fruit. Identical trees, one per person. The number of fruits per tree is the dividend, and its growth rate follows a Markov chain over a finite number of states. You buy and sell trees at a price, and the one-period return on a tree is tomorrow's price plus dividend over today's price.

MIGUEL: Standard so far. Where do the two dials come in?

MEI: In the preferences, equation four. Utility today is an aggregator of two things: consumption today, and the expected value of utility tomorrow. V t equals U of c t and the expectation of V t plus one. It's recursive. Instead of adding up utility from consumption period by period, you combine today's consumption with a summary of the future.

MIGUEL: Isn't that what the standard model does too?

MEI: In the standard model the aggregator is linear in expected future utility, so the recursion unwinds into a sum. Here the aggregator in equation five is a nonlinear function with three parameters. Beta, the discount factor, between zero and one. Rho, the inverse of the elasticity of intertemporal substitution. And gamma, the Arrow-Pratt coefficient of relative risk aversion for static gambles.

MIGUEL: And when gamma equals rho?

MEI: Then you get back time-additive expected utility, up to a monotone transformation. So the old model is a special case, the knife edge where the two dials are tied together.

MIGUEL: Where does this come from? It looks like someone just wrote down a formula.

MEI: The foundations are Kreps and Porteus, 1978. Their axioms allow agents to care about when uncertainty is resolved, on top of what the final outcome is. Under expected utility you're indifferent between learning the result of a lottery now or in ten years if you can't act on it. Here you aren't.

MIGUEL: Give me the timing thing in one example.

MEI: You hold a lottery ticket that pays in ten years. Would you rather know the result today or in ten years? Under expected utility, if you can't change anything in between, you're indifferent. Kreps and Porteus allow you to prefer early resolution, or late. That extra attitude is what breaks the link between gamma and rho. Weil also describes these preferences as a stochastic generalization of endogenous time preference: under uncertainty the effective discount factor becomes time- and state-dependent.

MIGUEL: Okay. And then the consumer maximizes.

MEI: Equation six is a Bellman equation with the aggregator in place of the usual sum. Equation eight is where things get interesting. The marginal utility of wealth still equals the marginal utility of consumption. But that marginal utility of consumption now depends on expected future utility, unless utility is time-additive. Weil says this introduces an effect "very similar, at a formal level," to nonseparabilities from durable goods or government purchases. That's why these preferences were a good candidate for solving puzzles.

MIGUEL: And the Euler equation?

MEI: Equation eleven. After, in Weil's words, "tedious but straightforward computations" in the appendix, the stochastic discount factor contains two pieces: consumption growth, as always, and the return on the market portfolio, raised to a power that depends on rho and gamma. So the covariance of an asset with the market matters for its excess return, next to its covariance with consumption. When gamma equals rho the market term disappears and you're back to the consumption CAPM.

MIGUEL: So it's a blend of the CAPM and the consumption CAPM. That sounds like good news for the model.

MEI: Weil notes it can explain why the consumption CAPM does so poorly empirically against the portfolio CAPM. But the general equilibrium implications, which are the point of this paper, don't support the model.

MIGUEL: Then equilibrium.

MEI: Each agent holds one tree, so consumption equals output, equation twelve. Weil looks for a stationary equilibrium where the price of a tree is a state-dependent multiple of output, a price-dividend ratio w i for each state. Plugging the Euler equation in gives a system of nonlinear equations, one per state, equation fourteen. From there you get the expected return on equity in each state, equation fifteen, the risk-free rate, equation sixteen, and the premium, defined as the ratio of the expected equity return to the safe rate, equation seventeen.

MIGUEL: A ratio rather than a difference.

MEI: A ratio, which matters later. One curiosity on page 408: even with gamma equal to zero, risk neutrality for static gambles, the premium on trees is nonzero unless rho is also zero. Timing risk is priced even when static risk isn't.

## The mechanics: when growth is i.i.d.

MEI: Now the main result, in two steps. First a case with a closed form. Suppose dividend growth is i.i.d., so today's state tells you nothing about tomorrow. Mehra and Prescott noted this isn't blatantly counterfactual: consumption growth shows only a small negative serial correlation.

MIGUEL: Then the price-dividend ratio is the same in every state.

MEI: Right, a constant w. And then the premium, equation twenty, depends only on the dividend growth process and gamma. The elasticity of intertemporal substitution drops out. Completely.

MIGUEL: Wait. The whole point was that the second dial would help. And it isn't even in the formula?

MEI: Here's the intuition from page 410. With i.i.d. growth and homothetic preferences, optimal consumption is a constant fraction of wealth. So consumption growth is proportional to the return on the market portfolio. The marginal rate of substitution then depends only on the market return, and the Euler equation collapses to equation twenty-one, the condition for a static portfolio problem with risk aversion gamma. The intertemporal program becomes, in Weil's words, "a sequence of disconnected static problems."

MIGUEL: So in an i.i.d. world the consumer is a one-period investor who keeps repeating himself.

MEI: Each period he solves the same portfolio problem with the same risk aversion gamma. The time dial only decides what fraction of wealth he puts aside, and that fraction is a constant, so it never touches the relative price of the risky and the safe claim. A footnote credits Robert Barsky with an analogous result in a two-period model, in 1986.

MIGUEL: So if nothing you learn today changes what you expect tomorrow, time doesn't matter, and the time dial does nothing.

MEI: Which confirms the intuition everyone had: gamma controls the premium, rho controls the safe rate. But it also proves that separating them can't help with the premium. For any rho, the premium is the same whether or not rho equals gamma. To get six point two percent you still need gamma of the order of forty. The equity premium puzzle, in the paper's words, "remains intact."

MIGUEL: Why did he insist on the ratio?

MEI: Because that's the version of the statement that is exact. The premium is independent of the elasticity "when defined in relative terms," as the ratio of the two gross returns. That's why equation seventeen set it up as a ratio from the start.

MIGUEL: Okay, but at least the rate is now free.

MEI: Free to go in the wrong direction. Page 411. Estimates put risk aversion between one and five, with theoretical and empirical grounds to think it's closer to one. Under the old restriction that implies an elasticity of substitution between zero point two and one. Most people believe consumers are much more averse to intertemporal substitution than that. So the realistic move is to lower the elasticity while keeping gamma near one. And from equation sixteen, that can raise the predicted safe rate far above the already too high levels of the old model.

MIGUEL: So the fix makes the interest rate worse.

MEI: In the realistic direction, yes. That's the i.i.d. case. The second step puts numbers on it with the actual Mehra-Prescott process.

## The numbers: Tables 1 and 2

MEI: Section 3.2. With persistent growth, equation fourteen has no closed form, so Weil solves it numerically. The Gauss programs are available on request, footnote 28. The process is Mehra and Prescott's two-state chain: growth of one point zero five four in the good state, zero point nine eight four in the bad one. The chance of staying in the same state is zero point four three, of switching zero point five seven, so growth is slightly mean reverting. In the long run each state has probability one half.

MIGUEL: And he builds a table.

MEI: Two tables, for beta of zero point nine five and zero point nine eight. Rows are the elasticity of intertemporal substitution, from infinity down to one forty-fifth. Columns are gamma, from zero to forty-five. Each cell gives the net premium and the net safe rate, in percent. Weil calls the results "as distressing" as Mehra and Prescott's.

MIGUEL: Start with the old model.

MEI: The old model is the diagonal, where gamma equals one over the elasticity. With beta zero point nine five: gamma one and elasticity one give a premium of zero point one two percent and a safe rate of seven point one four. Gamma twenty and elasticity one twentieth give a premium of six point two five, close to the target, and a safe rate of eighteen point six five percent. With beta zero point nine eight those two rates fall to about four and fifteen. That's the Mehra-Prescott dilemma in two cells.

MIGUEL: Now off the diagonal. Does the dilemma go away?

MEI: It does, and Weil says so plainly. For any elasticity, raising gamma raises the premium and lowers the safe rate. For any gamma, lowering the elasticity raises both the premium and the rate. Weil admits in a footnote that the rationale for that second effect is "more obscure," and that these comparative statics depend on the output process. Raising beta from zero point nine five to zero point nine eight leaves the premium alone and cuts the rate by about three points. So with two dials you can steer.

MIGUEL: Why does beta only move the rate?

MEI: Footnote 20: a larger beta means less impatience, more saving, and so a lower safe rate in equilibrium. Patience changes how much people want to lend. The premium is about how much they fear the risky claim.

MIGUEL: Then steer to the target.

MEI: Page 414. Gamma of about forty-five, an elasticity of zero point one zero instead of the one forty-fifth the old model would force, beta zero point nine five: premium five point seven two percent, safe rate zero point eight five. Almost perfect.

MIGUEL: Forty-five.

MEI: Forty-five. Weil concedes it's an improvement over what Mehra and Prescott could achieve, and then says the fit relies on an implausibly high coefficient of risk aversion.

MIGUEL: What about believable numbers?

MEI: Gamma one, as the evidence suggests, and an elasticity of zero point one, which is Hall's estimate and Campbell and Mankiw's. The model then predicts a premium of zero point four five percent, instead of six point two. And a safe rate between twenty and twenty-five percent, instead of zero point seven five. In the tables, twenty-four point nine six with beta zero point nine five and twenty-one point zero eight with zero point nine eight. Footnote 22 adds that the argument also goes through with gamma equal to three.

MIGUEL: Twenty-five percent risk-free. I'd like to open a savings account in that economy.

MEI: And look at the corner of Table 1. Gamma forty-five with elasticity one forty-fifth: a premium of seventeen percent and a safe rate of minus nine point two two. Footnote 21 is my favorite. Weil won't allow beta above one, a negative discount rate, although, he says, that's what you'd find if you tried to estimate it. He compares it to Blanchard's model with stochastic lifetimes, where estimates of the death probability come out negative. "A value of beta above one or a negative death probability are a computer's solution of the risk-free rate puzzle."

MIGUEL: The computer solves it by making people immortal and increasingly patient.

MEI: Which tells you how badly the model wants a lower rate.

## The two puzzles

MEI: Here's the key paragraph, pages 414 and 415. The failure is now more serious than under the old restriction. Before, you could blame the dilemma, the inability to move the two rates independently. Now there's no dilemma. So the failure comes from two basic facts. One: there isn't enough aggregate consumption risk in this economy to explain a high premium if agents are only moderately risk averse. Two: average consumption growth, one point eight percent a year, is too high to be consistent with a very low safe rate if agents are extremely averse to intertemporal substitution.

MIGUEL: Say the second one again, slowly.

MEI: If you hate uneven consumption and you know consumption will be almost two percent higher next year, you want to borrow against that future to smooth things out. Everybody wants to borrow, nobody wants to lend, and the interest rate has to rise until people accept the growth. For it to sit at zero point seven five percent, people would have to be nearly indifferent to the unevenness, which is the opposite of what the estimates say.

MIGUEL: And the first one, the risk one, is Mehra and Prescott again?

MEI: Restated without the dilemma. Aggregate consumption growth barely varies: five point four percent in the good state, minus one point six in the bad one. Whatever the elasticity, that little variation only buys a six percent premium if people are terrified of it, gamma around forty. Footnote 24 adds that the appropriate measure of risk is the one implied by the Euler equation, which includes the market return, and it still isn't enough.

MIGUEL: So two puzzles.

MEI: In Weil's words: the equity premium puzzle, why is the risk premium so high, and the risk-free rate puzzle, why is the risk-free rate so low. Mehra and Prescott couldn't separate them because their preferences tied the two together. The rate puzzle was already visible under the old restriction, for beta zero point nine eight and gamma one the predicted rate is four percent, but it becomes much starker once the elasticity is allowed to fall to realistic values.

## Limits

MIGUEL: How robust is it?

MEI: Section 3.3. Change the output process while keeping its first two moments at historical values and both puzzles survive, as Mehra and Prescott's results did. Weil gives a loose summary: the rate puzzle is about the average growth of consumption, the premium puzzle about its variability.

MIGUEL: And catastrophes? Rietz had just proposed a disaster state.

MEI: The result isn't robust to extremely catastrophic scenarios à la Rietz, which Weil in footnote 25 calls "somewhat absurd." It survives mildly disastrous states for reasonable risk aversion, as Mehra and Prescott argued in their reply to Rietz.

MIGUEL: Other limits?

MEI: Weil lists them himself. Is equity truly equity in the model? Within the model, yes. Is the exchange economy a problem? Mehra showed in 1987 that the returns from a production economy are included in those of an exchange economy, so no. But calibrating dividends as the consumption of nondurables and services is, in Weil's words, "somewhat arbitrary and not inconsequential." The economy is closed, so consumption must equal domestic output.

MIGUEL: Why does the closed economy matter?

MEI: Because in a world with trade a country can consume more or less than it produces, so the consumption process that prices assets needn't be the output process. And the isoelastic form is itself a restriction: Constantinides's habit formation preferences, still a mimeo in 1989, replicated first moments of returns much better, though second moments less so.

MIGUEL: Habit formation is time-nonseparable too.

MEI: Along a different axis. Weil describes habit preferences as time-nonseparable but state-separable, so they bend the standard model in a different direction than Kreps-Porteus preferences do.

MIGUEL: So where does Weil think the answer is?

MEI: The conclusion is clear about it. Relaxing the small assumptions can only help, but their potential "pales" before two fundamental tenets: the representative agent and complete markets. Weil points to work by Mankiw and others showing that undiversifiable individual consumption risk raises the premium, because individual consumption is riskier than the aggregate, and lowers the safe rate, because people pay more for a safe claim. Heterogeneity and market imperfections, he writes, are "likely to hold center stage."

MIGUEL: So the man who added the second puzzle also pointed at the exit.

MEI: One legacy note from outside the paper. Kocherlakota's 1996 survey attributes the name "risk-free rate puzzle" to Weil, and the preference class is cited today as Epstein-Zin-Weil. Those preferences became the foundation of a large part of later asset pricing, including the long-run risk models. The paper that showed they don't solve the puzzle on their own made it harder to forget what they can and cannot do.

## Wrap-up: the recap

MEI: Recap time. Question: do preferences that separate risk aversion from intertemporal substitution solve the equity premium puzzle?

MIGUEL: Method: a Lucas tree economy with Kreps-Porteus recursive utility and three parameters, beta, rho and gamma. A closed form when growth is i.i.d., and numerical solutions on the Mehra-Prescott two-state process for a grid of parameters.

MEI: Takeaway one: with i.i.d. growth the premium doesn't depend on the elasticity of intertemporal substitution at all, so the second dial can't help. You still need risk aversion around forty.

MIGUEL: Takeaway two: with persistent growth the dilemma disappears and you can fit both rates, but only with gamma near forty-five. At gamma one and an elasticity of zero point one, the model gives a premium of zero point four five percent and a safe rate above twenty.

MEI: Takeaway three: that failure reveals two separate puzzles. Too little aggregate risk for the premium, and consumption growth of one point eight percent too high for a safe rate of zero point seven five if people dislike uneven consumption.

MIGUEL: Conclusion: look at heterogeneity and incomplete markets. Main limit: a representative agent in a closed exchange economy with dividends equal to consumption, and no disasters.

MEI: And the lesson for modelers: when a fix gives you a new degree of freedom and the data still refuse, you've learned something about the data.

MIGUEL: My lesson: if your model needs people to be immortal to match the interest rate, check the people before you check the rate. Wait. Can I say I'm risk averse but temporally substitutable? Is that a flirting line?

MEI: It's a footnote. Thanks for listening, and go read Weil 1989.

MIGUEL: Twenty-one pages, no risk, immediate gratification. See you next time.

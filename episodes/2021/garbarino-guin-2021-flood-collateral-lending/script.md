# The Finance and Economics Papers Podcast: The Appraiser Stayed Dry. Garbarino and Guin (2021) on Lender Valuations after a Flood

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Garbarino, N., & Guin, B. (2021). High water, no marks? Biased lending after extreme weather. *Journal of Financial Stability*, 54, 100874.
- **Read the paper:** https://doi.org/10.1016/j.jfs.2021.100874
- **Topics:** Climate finance; flood risk; mortgage lending; collateral valuation; household finance; banking; difference-in-differences
- **Length:** 23 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, a paper with the best title in climate finance. Nicola Garbarino and Benjamin Guin, "High water, no marks? Biased lending after extreme weather," Journal of Financial Stability, 2021. Thirteen pages, and a very clean test of whether banks notice when the collateral gets wet.

MIGUEL: High water, no marks. As in, no marking to market?

MEI: Exactly that pun. Here's the hook. In the winter of 2013 to 2014, the Thames valley and the east coast of England flooded for weeks. House prices in the flooded streets fell by about four percent relative to their dry neighbors. Then the owners refinanced their mortgages, and the bank had to put a value on each house. The bank's valuations did not fall. Not by four percent, not by one. The flooded house and the dry house down the road got the same number.

MIGUEL: So the market marked the house down and the bank didn't.

MEI: And then the bank didn't charge more or lend less either. Now the authors. Both wrote this at the Bank of England. Benjamin Guin holds a PhD in economics and finance from the University of St. Gallen, joined the Bank in 2016, and is a senior economist in its Prudential Policy Directorate. His work is on prudential policy, credit and housing, including several papers on green mortgages.

MIGUEL: And Garbarino?

MEI: Nicola Garbarino is listed at the Bank of England and at the ifo Institute in Munich. He and Guin have kept working on floods together: with Jonathan Lee they later published a paper on subsidized flood insurance and real estate markets in the Journal of Risk and Insurance.

MIGUEL: Two central bankers asking whether banks are asleep. Awkward staff meeting.

MEI: Two details from the paper. It was received in February 2019 and accepted in June 2020, in a special issue on climate risks and financial stability. And the acknowledgments thank Sumit Agarwal, whose method on inflated appraisals in the US housing boom is the backbone of this paper. Let's start with the puzzle.

## The problem

MIGUEL: What's the question, precisely?

MEI: Regulators were starting to worry that banks underestimate climate risk. But most of that debate runs on scenarios: what if sea levels rise this much by 2050. The authors say that's a hard test with uncertain assumptions. So they set what they call "a low bar." Forget the future. A real flood happened. Did lenders use the information that was already in local house prices?

MIGUEL: Define mark to market for me, in this setting.

MEI: When you refinance a mortgage, there's no sale, so the lender has to estimate what your house is worth. Marking to market means using the latest local transaction prices. If houses on your flooded street are now selling for four percent less, a marked-to-market valuation falls four percent. If the valuation doesn't move, it is biased upward relative to the market.

MIGUEL: Why does the valuation matter so much? It's just a number in a file.

MEI: Because in the UK, the loan-to-value ratio is the single most important input into your mortgage rate and the amount you can borrow. Rates jump at LTV thresholds, and borrowers bunch just below them. If the valuation falls and your loan doesn't, your LTV rises, you may cross a threshold, and you pay more. So an upward-biased valuation quietly protects flooded borrowers from a rate increase, and quietly leaves the bank with more leverage than it thinks it has.

MIGUEL: And the setting is English, not American. Does that matter?

MEI: A lot, and in a useful way. Three features. First, flood insurance in the UK is private and bundled into standard home insurance; every mortgage borrower must have it. Second, over 90 percent of UK borrowers take a fixed rate that lasts two to five years, after which the rate resets about two percentage points higher. About 80 percent refinance within a year of the reset. Third, that reset date was set years before the flood. So the timing of refinancing is, in the authors' words, quasi-exogenous: people refinance because their deal expired, not because they got flooded.

MIGUEL: So the flood picks who gets wet, and the mortgage contract picks when they walk into the bank. Neither is chosen in response to the other.

MEI: That's the identification in one sentence.

## The setup

MIGUEL: Tell me about this flood.

MEI: December 2013 to February 2014. The Thames catchment, the largest in the UK, had its highest winter rainfall on record. River flows stayed above the high-flow benchmark for 76 consecutive days; the previous record was 30. In February 2014 the Thames was flowing at almost three times its long-run average. On the east coast, the biggest tidal surge since 1953. Damage: 1.3 billion pounds, about 1.7 billion dollars.

MIGUEL: Is that a lot?

MEI: The authors put it in perspective. The 99th percentile of US natural disasters costs about half a billion dollars, so this is well above that. But Katrina and Harvey each cost over 125 billion. Their phrase: "damaging, but not catastrophic," and arguably more representative of normal flooding than the hurricanes the US literature studies.

MIGUEL: Data.

MEI: Three layers. Houses: HM Land Registry, every property sale in England since 1995. In the affected regions that's 2.85 million properties. They keep the ones sold at least once in the three years before the flood, November 2010 to October 2013, and sold or refinanced at least once in the three years after, March 2014 to February 2017. That gives a repeat-sales panel of 80,492 properties.

MIGUEL: And mortgages?

MEI: The Financial Conduct Authority's Product Sales Database: every new mortgage and every refinancing with a new lender since 2005, topped up with the stock of outstanding loans in 2017 to catch people who refinanced with the same lender. From 2.2 million mortgages they build 38,747 refinancing pairs where the first transaction is a purchase before the flood and the second is a refinancing after. For those they see the lender's valuation, the loan amount, the interest rate, income, age and LTV.

MIGUEL: And the water?

MEI: The Environment Agency provides flood outlines as map layers, with the start and end date of each flood and its area, mapped to postcode units. A postcode unit is tiny: about sixteen properties. Then two flood risk measures. The Environment Agency's public flood maps, which got a major update in February 2014, and a private one: JBA Risk Management's Matrix Scores, which combine flood probability and depth and are used by about 80 percent of UK insurers to price policies. JBA is what moves your premium; the EA map is what your solicitor shows you.

MIGUEL: Now the treatment groups.

MEI: Three. "Flood long": postcode units flooded for 50 days or more, the median duration. "Flood short": flooded for up to 49 days. "Risk up": not flooded, but the Environment Agency's flood probability rose by at least 0.8 percentage points in the update. The control group is everything else: neither flooded nor re-rated.

MIGUEL: Why split long and short?

MEI: Because this flood had outlier postcodes under water for more than 90 days, and the authors wanted to catch nonlinearity: a long flood is more likely to do lasting damage and to count as news about risk. It turns out to be the whole story.

MIGUEL: Here's my worry. People who live by the river are not random.

MEI: And Table 1 confirms it. Long-flood properties sit 229 meters from water on average; controls sit 745 meters away. Flooded homes are more expensive, around 400,000 pounds against 238,000. Flooded borrowers earn more, about 98,000 pounds against 64,000, are older, and have lower loan-to-value ratios, around 70 versus 73. In the authors' words, borrowers with low credit risk self-select into high flood risk areas. The waterfront is an amenity, and rich people buy amenities.

MIGUEL: So the control group is poorer, more leveraged and inland. Apples and oranges.

MEI: Which is why they match. A logit model predicts the probability of being in the flood group from observables, and each treated observation is paired with its ten nearest control neighbors by propensity score. The matched controls are closer to water, pricier, and have higher-income, lower-LTV borrowers, much more like the treated group. Same for the Risk up group, though it was already similar to the full control.

MIGUEL: And the regression?

MEI: Repeat transactions. The outcome is the change in the log value of the same property between its pre-flood sale and its post-flood transaction. The first is always a sale, so you start from a real market price. The second is either a sale or a refinancing valuation. On the right: dummies for Flood long, Flood short and Risk up, which give the effect on sale prices. A dummy for "the second transaction was a valuation," which gives the average gap between valuations and prices. And the interactions of that dummy with the three treatments, which are the paper's object: the valuation bias.

MIGUEL: Fixed effects?

MEI: Postcode district by year, for both the first and the second transaction year. A district has about 6,000 properties in the sample, so you're comparing houses in the same neighborhood that transacted in the same years. Plus controls for distance to water, the initial price, and the initial LTV. Standard errors clustered by district.

## The mechanics: prices versus valuations

MIGUEL: Table 3. Give it to me.

MEI: Column one, the full sample. Long flooding cuts sale prices by 4.2 percent relative to dry homes in the same district. Short flooding: nothing, minus 0.4 percent and insignificant. Risk up: a small rise of 1.1 percent, significant, and the authors call it surprising.

MIGUEL: Hold that one. Now the bias.

MEI: Flood long times Valuation: plus 3.2 percent, significant at the one percent level. So when the second transaction is a bank valuation instead of a sale, the flooded house loses 4.2 and gets 3.2 back. Net, the valuation barely moves. Flood short times Valuation: zero. Risk up times Valuation: minus 0.6, insignificant in the full sample.

MIGUEL: And the valuation dummy by itself?

MEI: Minus 3.4 percent. Valuations are on average 3.4 percent below comparable sale prices, which the authors read as a general margin of conservatism. Lenders shade everything down a bit. They just don't shade the flooded houses down more.

MIGUEL: Matched samples?

MEI: Columns two and three. Price effect of long flooding: minus 3.3 percent, then minus 2.6 with property controls. Valuation bias: plus 2.9 in both. Standard errors widen because the sample drops to about 8,000, but everything stays significant. In the Risk up matched sample, prices rise 1.0 to 1.8 percent and the bias turns significantly negative, minus 1.2 to minus 1.3. So for re-rated homes the market went up and the bank didn't follow that either.

MIGUEL: So the bank's number is sticky in both directions.

MEI: Sticky is the word. And a context number: average property values in the sample rose 21.8 percent between the two transactions. This was a boom. The flood effect is a four-point dent in a twenty-two point climb, and the valuations climbed with everyone else.

MIGUEL: What about spillovers? If a whole district floods, your dry control houses are also hurt, and you'd underestimate the effect.

MEI: Table 4 swaps district fixed effects for local-authority fixed effects, a much wider area with many more far-away controls. The coefficients barely change: minus 3.8 on prices, plus 3.5 on bias. So spillovers were limited, consistent with a damaging but not catastrophic event that didn't wreck public infrastructure.

## The mechanics: loan terms

MIGUEL: Okay, the valuation didn't move. Did the bank compensate another way? Higher rate, smaller loan?

MEI: Table 5. In the full sample, yes, a little: refinancing rates are 31 basis points higher after long flooding and 21 after short flooding, with Risk up at zero. Loan amounts rise 1.6 percent for long and 5.9 percent for short floods, the latter only marginally significant.

MIGUEL: Rates up, loans up? That's an odd pair.

MEI: And it doesn't survive. With the matched sample and property controls, the rate effects shrink to 14 and 9 basis points and lose significance. The loan amount effect for short floods drops to 3.9 percent, insignificant, and for long floods turns to minus 2.4, also insignificant. The authors' reading: the raw rate effect reflects different trends between low-LTV and high-LTV borrowers, not a flood premium. Their conclusion, verbatim: "we do not find evidence that lenders adjust substantially their mortgage contract terms in response to flood risk."

MIGUEL: So three margins, three nothings. No markdown, no rate, no smaller loan.

MEI: Three nothings and one something: the market price did fall. The bank is the only party not reacting.

## The mechanics: why? The index story

MIGUEL: Why would a bank ignore a four percent price drop on its own collateral?

MEI: Section 4.3 is the detective work. Banks can value a property three ways: send a surveyor, run an automated valuation model, or desk-value it by rolling the last sale price forward with a house price index. Surveyors are expensive and automated models were still new in 2014. So the hypothesis is that lenders used published indexes, from the Office for National Statistics or the big lenders Nationwide and Halifax, which aggregate at the local authority or regional level.

MIGUEL: And a regional index can't see one flooded street.

MEI: Figure 3 is the proof. Average the change in sale prices and the change in valuations within each postcode unit, sixteen houses, and plot one against the other. If banks marked to local prices the slope would be one. The correlation is 0.26. Do the same at the local authority level: correlation 0.95. At the regional level: slope exactly one. Valuations track prices perfectly at the scale of a region and barely at the scale of a street. That's what an index does.

MIGUEL: So the bank isn't ignoring the flood. It's using a tool that can't see it.

MEI: And the consequence is a cross-subsidy. Within a region, flooded homes are over-valued and dry homes slightly under-valued. The authors note that the net effect on a lender's portfolio is ambiguous, but the micro-level risk is mispriced.

MIGUEL: Two more checks. Did the flood actually tell anyone anything new?

MEI: Table 6. After the flood, JBA's insurer risk scores rose by 3.19 points in long-flood postcodes, 1.30 in short-flood ones, and 0.58 in controls, differences that are significant. The public Environment Agency measure barely moved. So the insurers' models learned from the flood, especially the long one, and the price drop lines up with where risk got re-rated. The authors suggest premiums may be a stronger channel than public maps for getting flood risk into prices.

MIGUEL: And the obvious alternative: flooded houses just got damaged, so of course they sold for less.

MEI: Table 7. All borrowers must be insured, so damaged homes get repaired, roughly to their previous state. And the share of refinancing loans taken out for home improvement is 10 to 12 percent in every group, flooded or not, with no significant differences. No evidence that flooded homes were under- or over-renovated. Not conclusive, but it points away from a quality story.

MIGUEL: And the Risk up puzzle: prices went up when the risk map got worse.

MEI: They flag it as a surprise and offer a guess: tighter planning restrictions in flood-risk zones constrain supply and push prices up, a Saiz-style argument. They say more data would be needed, and they leave it there.

## The numbers

MIGUEL: Numbers to keep.

MEI: 119,239 repeat transactions, of which 38,747 refinancings. A flood of 1.3 billion pounds, 76 days of high flow. Long flooding: sale prices down 4.2 percent, down 2.6 to 3.3 matched. Valuation bias: plus 2.9 to 3.2, nearly a full offset. Short flooding: nothing on either. Risk up: prices up 1 to 1.8, bias minus 1.2. Rates: plus 31 and 21 basis points raw, 14 and 9 and insignificant matched. Loan amounts: nothing that survives. Correlation of valuation changes with price changes: 0.26 at the postcode unit, 0.95 at the local authority, 1 at the region. Flooded borrowers: 98,000 pounds of income against 64,000, LTV 70 against 73, 229 meters from water against 745.

## Limits

MIGUEL: What do the authors concede, and where would you push?

MEI: They concede they don't disentangle the channels behind the price fall: new risk information, perception, insurance premiums, damage. Their object is the gap between prices and valuations, not the price fall itself. They concede the home-improvement proxy covers only a minority of loans. They flag that the whole study is about refinancing, not new originations, where a surveyor often visits and the valuation equals the sale price. And it's one moderate flood in one country with private insurance, so external validity to American hurricanes is an open question.

MIGUEL: Your pushes?

MEI: Three. First, power. There are 728 long-flood observations in a sample of 119,000, and under 200 in the rate regressions. The nulls on rates and loan amounts are nulls with wide intervals, so "no effect" means "no detectable effect." Second, the flooded borrowers are richer and less leveraged, and the authors themselves say that may be why they find no deleveraging where Gallagher and Hartley found it after Katrina. A low-LTV borrower whose valuation falls four percent may not cross any threshold, so the bank's sticky number may not have cost the bank much here. Third, the mechanism is inferred from correlations across aggregation levels, not from observing which valuation method each lender used.

MIGUEL: Is that good news or bad news for the bank?

MEI: The paper gives both sides. Microprudentially it's bad: over-valued collateral under-prices credit risk and inflates risk-based capital ratios, the Schüwer, Lambert and Noth concern. But from the system's point of view, the authors note that banks marking collateral down right after a flood could stop households borrowing to rebuild. The sticky valuation is an accidental forbearance. And they end with a prediction: automated valuation models with granular data will remove the bias, and the cross-subsidy with it, and the Bank of England's own climate stress tests may want postcode-level data rather than regional indexes.

## Wrap-up: the recap

MIGUEL: Recap. One minute. The question?

MEI: After a severe flood, do mortgage lenders mark their collateral valuations down in line with local house prices, and if not, do they compensate through interest rates or loan amounts?

MIGUEL: The method?

MEI: Matched difference-in-differences on repeat transactions around the English winter floods of 2013 to 2014. Land Registry sales and FCA mortgage data give 119,239 properties transacted before and after, 38,747 of them refinancings with the lender's valuation. Treatment is flood duration at the postcode-unit level, long or short, plus a group whose flood-risk rating rose. Propensity-score matching to ten nearest controls, district-by-year fixed effects, and the UK's fixed-rate reset dates make the refinancing timing quasi-exogenous.

MIGUEL: Main takeaways?

MEI: One: long flooding cuts sale prices by 2.6 to 4.2 percent, but lender valuations show a positive bias of 2.9 to 3.2 percent, so they don't fall. Two: lenders don't offset this with rates or loan amounts; raw rate effects of 21 to 31 basis points vanish after matching. Three: valuations track regional house price indexes, correlation 0.95 at the local authority level but 0.26 at the street level, and flooded borrowers are richer and less leveraged than their neighbors.

MIGUEL: And the conclusion?

MEI: Lenders did not track the impact of extreme weather after the fact; they treated the flood as a one-off and leaned on indexes too coarse to see it. The main limit is one moderate flood, refinancing only, and small treated samples behind the null results on loan terms.

MIGUEL: And my takeaway: if your house floods in England, don't sell. Refinance.

MEI: Thanks for listening to The Finance and Economics Papers Podcast.

MIGUEL: See you next time. And remember: the water finds the house, but the index never does.

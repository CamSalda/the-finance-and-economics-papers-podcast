# The Finance and Economics Papers Podcast: Hot Weather, Cold Feet. Duan and Li (2024) on Climate Change Beliefs and Mortgage Lending

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Duan, T., & Li, F. W. (2024). Climate change concerns and mortgage lending. *Journal of Empirical Finance*, 75, 101445.
- **Read the paper:** https://doi.org/10.1016/j.jempfin.2023.101445
- **Topics:** Climate finance; mortgage lending; household finance; banking; beliefs and attention; behavioral finance
- **Length:** 29 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, a paper about what happens to your mortgage application when the loan officer has had a hot summer. Tinghua Duan and Frank Weikai Li, "Climate change concerns and mortgage lending," Journal of Empirical Finance, 2024. Twenty-nine pages, and one of the first papers to show that beliefs about climate change move real credit decisions.

MIGUEL: Hot summer, fewer mortgages. That's the hook?

MEI: Here's the hook. Take every mortgage application in the United States from 1990 to 2016, twenty-seven years of them. Then ask: in counties where the last three years were unusually warm compared to the county's own history, did lenders approve fewer loans? The answer is yes. One degree Fahrenheit of warmth above normal cuts the approval rate by almost one percentage point and the dollar volume of new loans by nearly seven percent. And the denials that rise are the ones that say "collateral."

MIGUEL: So the house, not the borrower.

MEI: The house. Now the authors. Tinghua Duan did his PhD in finance at the University of Edinburgh. He wrote this paper at IESEG School of Management in Lille, France, and since 2024 he is an associate professor of finance at EDHEC Business School, working on climate finance and ESG.

MIGUEL: And Li?

MEI: Frank Weikai Li is at the Lee Kong Chian School of Business at Singapore Management University. He did his PhD in finance at the Hong Kong University of Science and Technology in 2017, and works on empirical asset pricing and climate finance. The two have kept publishing together, including a paper on whether carbon risk is priced in corporate bonds.

MIGUEL: A climate finance duo. Lille and Singapore.

MEI: Two stories from the paper itself. First, the title changed. It first circulated as "Worrying about Climate Change: Evidence from Mortgage Lending." Second, the acknowledgments. Among the discussants is Kristle Cortés, who wrote the paper on how banks move capital after natural disasters, which this paper later has to rule out as an alternative explanation. Okay, let's start with the question.

## The problem

MIGUEL: So what's the question, exactly? Whether lenders believe in climate change?

MEI: Whether their beliefs change what they do. The paper opens with a quote from Larry Fink's 2020 letter to CEOs, asking what happens to the thirty-year mortgage if lenders can't estimate climate risk over such a long horizon. And the authors list why mortgages are the perfect place to look. The collateral is a house, which floods and burns. The maturity is up to thirty years, so climate risk may well show up before the loan is paid. A house can't relocate the way a firm can. And mortgage approvals are made by local loan officers, who have discretion.

MIGUEL: The last one is the key, right? Someone has to have an opinion for the opinion to matter.

MEI: That's the whole design. If a computer approved every loan from a credit score, there would be nobody to worry about the weather. The authors cite earlier work, Tzioumis and Gee, and Cortés, Duchin and Sosyura, showing that loan officers' discretion and even their mood affect approvals.

MIGUEL: Fine. But how do you measure what a loan officer believes about the climate? You can't survey every bank branch since 1990.

MEI: You can't. So they need a proxy, something that varies over time and across places and that moves beliefs. And they borrow a well-known result from climate science and psychology: people believe in global warming more right after they personally experience unusually warm weather. The paper calls this the "local warming" effect and cites a string of studies, including Li, Johnson and Zaval in 2011 and Zaval and coauthors in 2014.

MIGUEL: Hold on. Local weather this year tells you nothing about the global trend. That's weather, not climate.

MEI: Right, and the authors agree. They even check it: in their data, a county's recent temperature anomaly does not predict its next one. The coefficient is statistically zero. Local anomalies are noise around the trend. So if local heat moves beliefs, that's a psychological fact, not a rational one. And they offer two names for it. The availability heuristic from Tversky and Kahneman: salient personal experience gets more weight than statistics. And attribute substitution: you answer the hard question, "is the planet warming," with the easy one, "has it been hot lately."

MIGUEL: So the paper is really: does a cognitive bias in loan officers show up in the mortgage market?

MEI: That's one way to say it. The authors frame it with a little Bayesian model. The posterior belief in global warming depends on how likely the evidence is under warming versus no warming. A fully rational agent who knows weather is public information would not update on local weather once you control for national weather. The fact that they do means they treat the local signal as more informative than it is. Two predictions come out: warm anomalies raise concern, and more extreme anomalies raise it more.

MIGUEL: And the null hypothesis?

MEI: The null is that local temperature does nothing to mortgages. Either because lenders think climate risk is irrelevant to a mortgage, or because they don't connect a hot summer to the big narrative. The alternative is that warm anomalies make lenders worry and pull back: fewer approvals, smaller volumes, or higher rates.

## The setup

MIGUEL: Let's build the dataset. Start with the weather.

MEI: Temperature from NOAA, the US weather agency. Five-kilometer gridded data from more than ten thousand stations, aggregated to monthly county averages for the forty-eight contiguous states, going back to 1895. The key variable is the temperature anomaly: this month's temperature in degrees Fahrenheit minus the county's average for the same month over 1961 to 1990. Then they take a thirty-six-month moving average.

MIGUEL: Why three years?

MEI: A single hot month is noise, and the belief literature is about accumulated experience. Three years is long enough to be felt and short enough to vary. And the anomaly is lagged one year relative to the mortgage outcome, so the weather comes first.

MIGUEL: What do these anomalies look like in the data?

MEI: Warm. Over 1990 to 2016, the average county was about 1.07 degrees Fahrenheit warmer than its 1961 to 1990 baseline. The twenty-fifth percentile is 0.89 degrees and the seventy-fifth is 1.25. So almost every county is above its own history. That's global warming showing up in the raw data. The within-county variation around that is what the paper uses.

MIGUEL: Now the mortgages.

MEI: The Home Mortgage Disclosure Act, HMDA. Any lender with a branch in a metropolitan area and above a size threshold must report every application it reviews, with the outcome, the loan amount, the applicant's income, race, and the county of the property. The authors take every application from 1990 to 2016, drop the ones withdrawn or closed for incompleteness, drop loans that were sold on to other institutions, and drop a short list of Fintech lenders.

MIGUEL: Why drop the loans that were sold?

MEI: To net out securitization. If a lender originates and immediately sells, the climate risk is somebody else's problem, so the lender's own worry shouldn't bind. Keeping only loans held on the books sharpens the test. Why drop Fintech, you'll see later; they come back as a control group.

MIGUEL: And this gets aggregated?

MEI: To the county-year. The final sample is 83,408 county-years, covering 3,105 counties. Two outcomes. The loan approval rate: approved applications over reviewed applications. Its mean is 0.70. And the log of the dollar amount originated and kept. The mean county-year originates about 191 million dollars, the median about 19 million, in 2016 dollars. That gap tells you a few big counties dominate the dollars.

MIGUEL: Is there an interest rate in HMDA?

MEI: Not for most of this period. So for pricing they use a second dataset: the loan-level files from Fannie Mae and Freddie Mac. Those cover conforming fixed-rate mortgages, the plain-vanilla loans the two agencies buy, with the interest rate, the FICO score, loan-to-value and the loan term, but only the first three digits of the zip code. That gives 12,042 zip-code-years for 709 areas, from 2000 to 2016. Average rate 5.33 percent, average FICO 739.

MIGUEL: And the belief data?

MEI: Two sources. Google Trends search volume for the topic "Global warming," monthly, by television market area, from 2004 to 2016. And the Yale Climate Opinion Maps, a county-level survey available from 2014 to 2018. From Yale they take two measures: "Worry," the share of adults somewhat or very worried about global warming, which averages 48 percent, and "Timing," the share who think warming is harming people now or within ten years, 39 percent.

MIGUEL: Okay. Now the regression. Don't read it, describe it.

MEI: It's a panel regression at the county-year level. The outcome, say the approval rate, on the left. On the right, the lagged thirty-six-month temperature anomaly, a set of controls, a county fixed effect, and a state-by-year fixed effect. Standard errors clustered two ways, by county and by year.

MIGUEL: Translate the fixed effects.

MEI: The county fixed effect removes everything permanent about a county: it's coastal, it's rich, it's always hot. The state-by-year fixed effect removes everything that happened to the whole state in a given year: a recession, a housing boom, a state law. What's left is: did this county, in this year, deviate from its own normal temperature more than the rest of its state did, and did its approvals deviate too?

MIGUEL: And the controls?

MEI: Applicant characteristics from HMDA: average loan-to-income ratio, average income, the share of minority applicants. And county economics: employment growth, wage growth, population growth. All winsorized at the first and ninety-ninth percentiles. The applicant controls matter because, as they show later, hot counties attract slightly worse applicants.

## The mechanics: beliefs first

MIGUEL: Before the mortgages, they check the proxy works?

MEI: Yes, Table 2, and it's a nice sanity check. First, attention. Regress the abnormal Google search volume for global warming on the temperature anomaly, with year-month fixed effects so you're comparing regions in the same month. The coefficient is positive and significant. When they split anomalies into quintiles each month, only the top quintile matters: a coefficient of 0.048, highly significant, and nothing for quintiles two to four.

MIGUEL: So mild warmth, nobody googles. Extreme warmth, everybody googles.

MEI: Exactly the nonlinearity Prediction 2 asked for. Then beliefs. Regress the Yale Worry and Timing shares on the anomaly, with state-by-year fixed effects. One degree Fahrenheit raises the worried share by 1.17 percentage points, about 23 percent of a standard deviation. And again the effect lives in the top two quintiles.

MIGUEL: So they've shown that the weather moves attention and beliefs, in their own data. Now, does it move money?

## The mechanics: approvals, volumes, prices

MEI: Table 3, the headline. Without controls, one degree Fahrenheit of anomaly lowers the approval rate by 1.17 percentage points. With controls, 0.88 percentage points, significant at the one percent level.

MIGUEL: Is 0.88 of a point a lot? The approval rate is 70 percent.

MEI: It's about 11 percent of the within-county standard deviation of the approval rate. So a county's normal year-to-year wobble in approvals, and heat explains a tenth of it. And remember, this is across all lenders, including the big ones with automated systems.

MIGUEL: And the quintiles?

MEI: Rank counties each year into five groups by anomaly. The warmest quintile has a 0.90-point lower approval rate than the coldest. The fourth quintile, 0.65 points. Quintiles two and three, small and insignificant. A clean staircase, which they plot in Figure 2 with confidence bands.

MIGUEL: Now the part I liked. The denial reasons.

MEI: HMDA lets the loan officer report up to three reasons for a denial: debt-to-income, employment history, credit history, collateral, insufficient cash, unverifiable information, and so on. The authors build two shares: denials that mention collateral, over all denials, and denials for every other reason, over all denials. One degree of anomaly raises the collateral share by 0.69 percentage points, significant. The other-reasons share does not move.

MIGUEL: Collateral is the house. So it's the loan officer saying "I'm not sure this property will be worth it."

MEI: And they do the arithmetic: 0.69 over 0.88 is 78 percent. Most of the drop in approvals is explained by extra collateral denials. If this were about the borrowers getting worse, you'd expect credit history or debt-to-income denials to rise. They don't.

MIGUEL: Volumes?

MEI: Table 4. One degree lowers the log dollar amount originated and kept by 0.0665, so about 6.65 percent. For the median county-year that's 1.26 million dollars; for the mean, 12.69 million. The top anomaly quintile originates 8.76 percent less than the bottom.

MIGUEL: And the interest rate?

MEI: Nothing. Table 5, on the Fannie and Freddie zip-code sample, with FICO, loan-to-value, loan-to-income and term as controls: the coefficient is 0.0001 and insignificant, and the quintiles are all zeros. Loan performance, Table 6, also nothing: the share of loans ninety days delinquent within two years doesn't respond to the anomaly.

MIGUEL: Wait. If lenders are worried about collateral, why don't they charge more?

MEI: Two answers. First, the authors say pricing in US mortgages is mostly set by centralized algorithms using hard information, FICO and loan-to-value, with little input from the loan officer. They cite Rajan, Seru and Vig. Approval is where the human discretion lives, so that's where the belief shows up. Second, a caveat they flag themselves: the pricing data is only conforming loans, which get sold to Fannie and Freddie. A lender who will sell the loan has little reason to price its own climate worry.

MIGUEL: And that squares with Nguyen and coauthors, who did find higher rates on sea-level-rise properties?

MEI: Yes, and the authors make that reconciliation. Nguyen, Ongena, Qi and Sila, 2022, found the pricing of sea-level risk mainly in non-conforming loans, the ones lenders keep. Different sample, different margin, consistent story.

## The mechanics: is it really the loan officer?

MIGUEL: Okay. Here's my pushback. Everything so far could be demand. It's hot, the local economy suffers, people move away, fewer good applicants, fewer loans. The loan officer never thought about the climate.

MEI: That's the central threat, and the paper spends its middle third on it. The authors concede the demand story is plausible: heat lowers labor productivity, crop yields, output, and could push people out. So they attack it from several angles. Angle one is already in the design: the approval rate is conditional on applying. If demand falls, fewer people apply, but the share approved shouldn't fall unless the lender changes behavior. And state-by-year effects plus county controls soak up a lot of the economy.

MIGUEL: But applicant quality could fall.

MEI: It does, a little. Appendix Table B3: hot counties have applicants with slightly higher loan-to-income and lower income, though the number of applicants doesn't change. That's why those are controls in the main regression. Angle two: restrict to counties with above-average growth in applications or in dollars applied, places where demand is booming. Table B5: the effect survives.

MIGUEL: Angle three?

MEI: Neighbors' disasters, and I think this is the most creative test. Take hurricanes, floods and wildfires from SHELDUS, a disaster loss database, with damages above one million dollars. Now look only at counties that were not hit, and count how many of their neighboring counties were. The idea: a flood next door shouldn't hurt your county's economy, but it should make your loan officer think about climate. Table B4: each additional neighbor hit lowers your approval rate by 0.2 percentage points and your volume by 1.8 percent.

MIGUEL: So the belief travels across the county line but the damage doesn't.

MEI: That's the logic. Angle four is the Fintech placebo, and it's my favorite. Following Buchak, Matvos, Piskorski and Seru, they identify seven online lenders: Quicken Loans, CashCall, Guaranteed Rate, Amerisave, Homeward, Movement and Summit Mortgage. These lenders process applications online with no local loan officer. If the heat effect works through loan officer beliefs, Fintech lending should show nothing. If it works through genuinely worse default risk in hot counties, Fintech should pull back too.

MIGUEL: And?

MEI: Table 8. Fintech lenders approve more and lend more in hot counties. The approval coefficient is plus 0.0075 and the volume coefficient plus 0.088, the mirror image of traditional lenders. The authors read this as Fintech partially filling the gap left by worried human lenders, which is consistent with Fuster and coauthors showing Fintech can expand supply more elastically.

MIGUEL: Hang on. If a hot county really were riskier, an algorithm would also see that. The algorithm doesn't pull back, the human does. That's the whole paper in one table.

MEI: Said like a referee. And angle five is the within-county comparison. Go down to the lender-county-year level, millions of observations, and add county-by-year fixed effects. Now the temperature anomaly itself is absorbed; you're comparing two lenders in the same county in the same year, who face the same applicants and the same local economy. Interact the anomaly with a dummy for small lenders, those in the bottom quartile by number of states they operate in.

MIGUEL: Small lenders meaning: a local loan officer with real discretion.

MEI: Right. Table 9: the interaction is minus 0.0057 for approvals and minus 0.073 for log volume, both highly significant. Same county, same year, same pool of borrowers, and the small local lender tightens more when it's been hot. The default risk story can't produce that, because default risk is the same for both lenders.

MIGUEL: And in the simpler split?

MEI: Table 7 does it in subsamples: minus 1.85 points for small lenders versus minus 0.69 for large, more than double, and the difference is statistically significant. They also run a within-lender version, Table B2, comparing the same bank across counties with lender-by-year effects: the officer in the hot county approves fewer loans than their colleague in the normal county.

## The mechanics: when do beliefs bite?

MIGUEL: So far: heat moves beliefs, beliefs move approvals, and the channel is the human. Can they show it's climate concern specifically, and not just "hot weather makes people grumpy"?

MEI: Three tests, all about where and when climate concern should matter most. First, sea-level rise. Using Hallegatte and coauthors' list of coastal areas exposed to flooding under a forty-centimeter rise, they flag exposed counties and interact. Table 10: in exposed counties, one degree cuts approvals by 2.0 percentage points and volume by 21.2 percent, roughly 1.5 times the effect elsewhere.

MIGUEL: So the same hot summer makes the Miami loan officer much more nervous than the Denver one.

MEI: Because for the Miami officer, "climate change" has a concrete meaning for the collateral. Second test, and this is the one that nails the mechanism: the Stern Review. On October 30, 2006, Nicholas Stern published his report on the economics of climate change, and public awareness jumped. The authors note that "An Inconvenient Truth" came out the same autumn. A difference-in-differences: three years before, 2003 to 2005, versus three years after, 2007 to 2009, dropping 2006.

MIGUEL: And before Stern?

MEI: Before Stern, temperature anomalies have no significant effect on approvals or volume. The coefficient is actually slightly positive and insignificant. After Stern, one degree cuts approvals by 2.1 points and volume by 9.7 percent. Table 11.

MIGUEL: Let me make sure I have this. The weather didn't change its meaning in 2006. The physical risk didn't change. What changed is that people had a story to attach the weather to.

MEI: That's the argument, and it's why the paper is about beliefs and not about climate. Same heat, no story, no effect. Same heat, with a story, a big effect. The third test is the continuous version: interact the anomaly with annual newspaper coverage of climate change from Boykoff and coauthors' media index of five national papers. The interaction is negative and significant for approvals. More coverage, more bite.

## The numbers

MIGUEL: Give me the numbers to remember, in one breath.

MEI: 83,408 county-years, 3,105 counties, 1990 to 2016. Average anomaly 1.07 degrees Fahrenheit above the 1961 to 1990 baseline. One degree of anomaly: approval rate down 0.88 points, about 11 percent of its within-county spread; dollar volume down 6.65 percent, 1.26 million dollars in the median county; collateral denials up 0.69 points, 78 percent of the approval effect. Interest rates and delinquency: zero. Small lenders minus 1.85 versus large minus 0.69. Sea-level-rise counties minus 2.0 points and minus 21 percent. After the Stern Review minus 2.1 points and minus 9.7 percent, before it nothing. Fintech lenders plus 0.75 points.

MIGUEL: And the robustness list?

MEI: Add the county house price index, survives. Drop the crisis years 2006 to 2010, survives. Control for actual disaster damages per capita from SHELDUS, survives, so it isn't the Cortés and Strahan channel of banks reallocating capital after disasters. Drop California, Florida, Louisiana, New Jersey and Texas, which hold about 70 percent of federal flood insurance policies, survives. And a placebo: randomly assign counties to the top quintile 500 times, re-estimate, and the real coefficient sits in the far left tail of the fake ones. Figure 3.

MIGUEL: Why the placebo?

MEI: The three-year moving average makes the regressor serially correlated, and serially correlated regressors on serially correlated outcomes can produce spurious significance. If the result were an artifact of that, random "hot" counties would produce it too. They don't.

## Limits

MIGUEL: What do the authors concede, and what would you push on?

MEI: They concede two things openly. The interest rate and default nulls come from conforming loans only, so they can't rule out that lenders price climate worry in the loans they keep. And the default risk channel is "difficult to fully rule out," because applicant quality may change in ways the econometrician doesn't see. The Fintech and within-county tests are their answer, and I find them convincing, but they rest on an assumption: that Fintech and traditional lenders in the same county face the same risk.

MIGUEL: What else?

MEI: Three things I'd raise. First, the belief data and the mortgage data barely overlap in time. Yale's survey is 2014 to 2018, Google Trends is 2004 onwards, and the mortgage sample starts in 1990. The chain "heat moves beliefs, beliefs move lending" is established in two separate samples, not one. Second, the paper never observes a loan officer's belief; it observes county weather and county beliefs. The officer is inferred. Third, effect sizes. One degree is a large anomaly; the interquartile range in the data is about a third of a degree. So for a typical county the implied change in approvals is a fraction of a point.

MIGUEL: Is that a criticism or a feature?

MEI: Both. A modest effect from an irrational update is exactly what you'd expect. The point isn't that heat crashes the mortgage market. It's that a bias you can measure in surveys shows up in who gets a house.

MIGUEL: And the authors' own conclusion?

MEI: They say lenders are "aware of the risks that climate change poses to the quality of their mortgage loans and are taking these risks into account." Whether that's good news depends on your view. If climate risk is real and underpriced, cautious lenders are doing the right thing for a bad reason. If the caution is a mood that comes and goes with the thermometer, then credit access depends on the weather, which is hard to defend. The paper sits in a line of work with Choi, Gao and Jiang on attention to global warming in stock markets, and Painter on municipal bonds, where markets price climate only once people are paying attention.

## Wrap-up: the recap

MIGUEL: Quick recap. One minute. The question?

MEI: Do lenders' beliefs about climate change affect how much mortgage credit they supply? And since you can't survey beliefs since 1990, they ask: does unusually warm local weather, which is known to raise climate concern, reduce mortgage approvals?

MIGUEL: The method?

MEI: A county-year panel of all US mortgage applications from 1990 to 2016, 83,408 observations. The treatment is the three-year average temperature anomaly against the county's 1961 to 1990 baseline, lagged a year. County and state-by-year fixed effects, applicant and economic controls. Then a battery of tests to separate the loan officer's belief from local demand and default risk: denial reasons, Fintech lenders as a placebo, lender size, within-county comparisons, neighbors' disasters, sea-level exposure, and a difference-in-differences around the 2006 Stern Review.

MIGUEL: Main takeaways?

MEI: One: a one degree Fahrenheit warm anomaly cuts the approval rate by 0.88 percentage points and loan volume by 6.65 percent, and the extra denials cite collateral. Two: it's the human. Small local lenders react twice as hard as large ones, and online Fintech lenders actually lend more in hot counties. Three: beliefs need a story. Before the Stern Review the heat effect is zero; after it, 2.1 points. And it's 1.5 times larger in counties exposed to sea-level rise.

MIGUEL: And the conclusion?

MEI: Lenders do account for climate change when they originate mortgages, but only when they believe in it, and that belief tracks local weather more than it should. The main limit is that pricing and default show nothing, in a sample of conforming loans only, and the loan officer's belief is inferred rather than observed.

MIGUEL: And my takeaway: if you're applying for a mortgage in Florida, do it after a cold winter.

MEI: Thanks for listening to The Finance and Economics Papers Podcast.

MIGUEL: See you next time. And remember: the thermostat in the bank is not the one you should worry about.

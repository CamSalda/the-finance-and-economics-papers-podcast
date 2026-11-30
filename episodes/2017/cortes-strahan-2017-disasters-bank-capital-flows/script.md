# The Finance and Economics Papers Podcast: Fifty Cents on the Dollar. Cortés and Strahan (2017) on How Banks Move Money after a Disaster

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Cortés, K. R., & Strahan, P. E. (2017). Tracing out capital flows: How financially integrated banks respond to natural disasters. *Journal of Financial Economics*, 125(1), 182-199.
- **Read the paper:** https://doi.org/10.1016/j.jfineco.2017.04.011
- **Topics:** Banking; internal capital markets; natural disasters; mortgage lending; securitization; deposit pricing; instrumental variables
- **Length:** 23 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, a paper about where the money comes from when a town floods and everybody needs a loan at once. Kristle Romero Cortés and Philip Strahan, "Tracing out capital flows: How financially integrated banks respond to natural disasters," Journal of Financial Economics, 2017. Eighteen pages, and the cleanest look I know at a bank's internal plumbing.

MIGUEL: Internal plumbing. Go on.

MEI: Here's the hook. A hurricane hits. Residents need to rebuild, so they borrow, and the local bank lends more. But a small bank can't conjure money. So where does it come from? The answer in this paper: from the bank's other counties. For every extra dollar a small bank lends in the disaster zone, it cuts almost fifty cents of mortgage lending in counties the disaster never touched. And it chooses carefully where to cut: not where it has branches, but where it lends from a distance.

MIGUEL: So the storm hits Louisiana and someone in Ohio doesn't get a mortgage.

MEI: That's the paper. Now the authors. Kristle Romero Cortés was an economist at the Federal Reserve Bank of Cleveland when she wrote this. She holds a PhD in finance from Boston College and is now an associate professor in the School of Banking and Finance at UNSW in Sydney, where she co-founded the RISE Finance Lab on responsible and sustainable finance.

MIGUEL: And Strahan?

MEI: Philip Strahan holds the John L. Collins Chair in finance at Boston College's Carroll School. PhD in economics from Chicago in 1993, seven years in research at the New York Fed, an NBER research associate, and an editor of the Journal of Financial Intermediation. Several of his earlier papers on branching and securitization are building blocks here.

MIGUEL: Boston College PhD, Boston College chair. Small world.

MEI: Two details from the paper. It was received in December 2015 and accepted in July 2016. And the acknowledgments thank the discussants, including Erik Gilje, whose shale-boom paper with Strahan is this paper's mirror image. Let's start with the question.

## The problem

MIGUEL: What's the question, in one line?

MEI: When credit demand jumps in one of a bank's markets, how does the bank smooth it? Does it find new money, or does it take money from its other markets? And if it takes, from where?

MIGUEL: Why natural disasters?

MEI: Because they are exogenous shocks to credit demand with a known date and a known place. After a disaster, people rebuild. FEMA pays some, insurance pays some, and households borrow the rest. Regulators even push banks to lend. The paper quotes an FDIC letter after the 2013 Colorado floods encouraging banks to extend repayment terms and ease terms for new loans. So demand for credit rises in the shocked county, for reasons that have nothing to do with the bank.

MIGUEL: And the theory they're testing?

MEI: Internal capital markets, in the sense of Jeremy Stein's 1997 model. A firm with several projects and limited outside funding moves money internally toward the best project and away from the rest. In conglomerates that's controversial because divisions fight over the money. But the authors say small multi-market banks are a clean case: fewer agency problems, real financial constraints, several markets.

MIGUEL: What has to be true for the effect to show up?

MEI: Two conditions, and the paper calls itself a joint test of them. First, the bank must face a financing constraint; otherwise it borrows in the interbank market and nothing is transmitted. Second, the bank must be able to move funds across its network. And a third condition decides whether anyone is hurt: the bank must provide something, information or monitoring, that other lenders can't replace. If it cuts lending where any other bank could step in, the aggregate effect is small.

MIGUEL: Let me guess the answer to the third one. They cut where they're replaceable.

MEI: That's the punchline, and we'll get to it. One more piece of context: this mechanism had been seen before, in booms rather than busts. Loutskina and Strahan showed in 2015 that the housing boom in the Sun Belt was financed partly by capital that branch networks and securitization pulled in from less booming areas. And Chakraborty, Goldstein and MacKinlay found that local business lending fell when banks chased housing booms elsewhere, except at the largest nationwide lenders. This paper looks at the same plumbing with a shock that nobody chose.

MIGUEL: A hurricane instead of a housing boom. Same pipes, different water.

MEI: Now the data, because the data are the paper.

## The setup

MIGUEL: Start with the disasters.

MEI: SHELDUS, the Spatial Hazard Events and Losses Database. For every event it records the date, the county, and property losses. They keep 2001 to 2010 and only disasters where the governor declared a state of emergency and formally asked FEMA for funds. That leaves 5,501 affected counties, about 500 a year, and 146 billion dollars of property damage.

MIGUEL: Where's the damage concentrated?

MEI: Table 1. Hurricanes are rare but hit 1,545 counties and account for 121 billion of the 146. Severe storms, ice and hail, hit over 3,000 counties but total only 15 billion. The median county loses almost nothing; the tails are enormous. The 99th percentile across all types is 510 million dollars in one county. Katrina alone is 67 billion over 149 counties. Hurricane Wilma, the second biggest, about ten.

MIGUEL: And the lending?

MEI: Mortgage originations under the Home Mortgage Disclosure Act. The public file has no dates, but the authors have the confidential version with the month of each loan. That matters because, as we'll see, the whole effect plays out within a year. They keep home-purchase loans only, and merge each lender with the FDIC's branch data to know where its branches are and how big it is. For prices, RateWatch gives branch-level deposit rates from 2006.

MIGUEL: Before the main test, they check the premise: does lending actually rise in the disaster county?

MEI: Figure 2. An event study at the county-month level: log mortgage originations on county and month fixed effects plus indicators from three months before to twelve months after each disaster. Before the shock, nothing; the F-test on the pre-period is 0.39, p-value 0.76. From month two, lending rises, peaks around month six at about three percent above normal, and fades to zero by month twelve. The post-period F-test is 3.65, p-value below 0.001.

MIGUEL: Three percent doesn't sound like much.

MEI: For mortgages. The authors note mortgages are probably not even the main market hit; construction loans would move more. Cortés's earlier work with Call Reports finds that banks with most of their branches in one hit market raise total lending by about 25 percent in the following year. The mortgage data are used because they are the only data that show both the lender and the location of every loan.

MIGUEL: Now the panel.

MEI: Bank by county by month, 2002 to 2010. For each bank, every county where it originated any mortgage in the prior calendar year is one of its markets, and once a county is in, it stays in. A bank lending in 25 counties generates 300 observations a year. Then they flag any county-month hit by a disaster, keep the flag on for twelve months, and drop those shocked county-months from the sample.

MIGUEL: Wait, they drop the disaster counties? I thought that was the point.

MEI: The point is the other counties. The shocked counties are where the demand comes from. The question is what happens in the bank's connected markets, the ones it lends in that weren't hit. So the shock becomes a bank-level variable: take the bank's change in dollar lending across all its shocked counties this month, and spread it evenly across its connected counties. They call it Disaster-Lending.

MIGUEL: And the regression?

MEI: The change in a bank's lending in a connected county, scaled by the bank's total lending, on twelve monthly lags of Disaster-Lending, also scaled. Two sets of fixed effects do the heavy lifting. County-by-month, which absorbs anything happening to demand in that connected county, since every lender there faces it. And bank-by-county, which absorbs the bank's permanent relationship with the place. Controls for log assets and loan-loss provisions. Standard errors clustered by bank.

MIGUEL: And the coefficient I should look at?

MEI: The sum of the twelve lags. Because both sides are in dollars, that sum reads as: per extra dollar lent in shocked markets, how many dollars change in each connected market. It should sit between minus one and zero. Minus one means every extra disaster dollar displaces a dollar elsewhere. Zero means the bank finds all the money outside.

MIGUEL: Here's my problem. The bank chose how much to lend in the disaster zone. A bank with cheap funding lends more there and also doesn't cut elsewhere. That's not demand, that's the bank.

MEI: Exactly the endogeneity they flag, and the fix is the nicest piece of the design. Instead of the bank's actual extra lending, use the property damage. Take the log of damage in each shocked county, give each bank a share equal to its share of that county's branches the year before, sum across the bank's shocked counties, and divide by the number of connected markets. They call it Property-Exposure. Damage is physical and the branch shares are predetermined, so it can't reflect the bank's funding choices.

MIGUEL: Does it predict the lending?

MEI: The first stage has a coefficient of 10.42 with a t-statistic above 300. It's a strong instrument. And they run most of the paper in reduced form, outcome directly on the instrument, to stay clear of any endogeneity and to capture the full effect of exposure.

MIGUEL: The exclusion restriction. Could damage hurt the bank directly, through loan losses, and that's why it cuts elsewhere?

MEI: They test it. Five measures of loan losses, only one rises significantly with exposure, and the results don't move when they include them. Second worry: spillovers to neighboring counties where the economy is depressed. They drop connected markets contiguous to shocked ones, and the results get stronger.

## The mechanics: the headline

MIGUEL: Results. Who cuts?

MEI: Table 3, by bank size. Small banks, under two billion dollars in assets: the sum of the twelve lags is minus 31.1 with an F-statistic of 113. Over seven million observations, 6,385 banks. Medium banks, two to ten billion: minus 22.6, not significant. Large, ten to a hundred billion: nothing. Mega banks, over a hundred billion: nothing.

MIGUEL: Why do only small banks react?

MEI: Two reasons the authors give. Big banks have cheaper external finance, so condition one fails. And the shocks are tiny relative to them. Even Katrina touched about five percent of the 2,777 counties where Bank of America lent mortgages in 2005. Most disasters are far smaller. So the test has little power for big banks, and the authors are careful to say they can't tell how a big bank would respond to a shock large enough to matter.

MIGUEL: And in dollars?

MEI: Table 4, small banks, with the actual lending change as the regressor. Ordinary least squares: minus 0.50. Instrumented with property damage: minus 0.46. So for each extra dollar in the shocked markets, 46 to 50 cents less in each connected market. Both are significantly different from minus one.

MIGUEL: Which means total lending still goes up.

MEI: Right. Half the money is diverted, half is found elsewhere. We'll see where. And there's a simpler version, Table 5: forget the lags and the dollars, just put a dummy equal to one for the twelve months after any disaster the bank is exposed to. Log originations in connected markets fall by about ten percent, with a t-statistic above ten. Then they add a second dummy for the twelve months before the disaster: coefficient minus 0.013, nowhere near significant. Parallel trends pass.

MIGUEL: Katrina check?

MEI: Table 6. Drop every bank-county-month touched by Katrina and the sum goes from minus 31.1 to minus 30.5. Drop the whole top percentile of disasters, same story. The log transformation of damage was chosen partly to tame Katrina, and it worked.

## The mechanics: where the cuts land

MIGUEL: Now the part you promised. Where do they cut?

MEI: Table 7 splits connected markets into core, where the bank has a branch, and non-core, where it lends without one. The sum for non-core markets is minus 38. For core markets, the interaction flips sign so hard that the combined effect becomes plus ten, not significant. All the cutting happens where the bank has no branch.

MIGUEL: Why does a branch matter?

MEI: Information. The paper cites a long literature, including Strahan's own work with Loutskina, showing that physical presence gives a bank better information on borrowers and collateral. That lets it earn rents, and it also makes those loans harder to sell. So the bank protects the markets where it has an edge and cuts where competitors know as much as it does.

MIGUEL: And inside the branch markets?

MEI: Table 8 keeps only core markets and splits by market share. Where the bank's share of originations is below the county median, lending falls by about the baseline amount, minus 35.8, p-value 0.04. Where its share is above median, nothing: the combined sum is minus 1.1. The bank cuts exactly where it matters least to its franchise.

MIGUEL: So the third condition fails on purpose. They cut where they're replaceable, so borrowers probably get the loan somewhere else.

MEI: That's the authors' reading: aggregate effects on credit supply in connected markets are likely small. Which is the opposite of what you'd fear from the headline.

MIGUEL: There was a footnote about timing that I liked.

MEI: The dynamics in Table 7. In core markets, lending drops sharply right after the shock and then rebounds hard from about month eight. The authors float an explanation they can't test: the bank sends its loan officers to the disaster zone, so for a few months there's nobody at home to process loans.

## The mechanics: the other two margins

MIGUEL: Fifty cents is diverted. Where's the other fifty?

MEI: Two more margins. First, loan sales. Table 9 splits lending into non-jumbo, below the conforming limit, 417,000 dollars in 2006, which Fannie Mae and Freddie Mac will buy, and jumbo, above it, which they won't. Non-jumbo lending falls by 34, jumbo by under ten. Then Table 10 splits each by whether the bank keeps or sells the loan. Non-jumbo loans retained on the balance sheet: minus 88. Non-jumbo loans sold: plus 54.

MIGUEL: Plus? They sell more?

MEI: They sell more. More than all of the decline in non-jumbo lending comes from retained loans, while sold loans rise. The bank keeps originating in connected markets but passes the conforming loans to the GSEs instead of funding them itself. Securitization is the pressure valve. In the jumbo segment, where selling is hard, sold loans don't move and retained loans fall.

MIGUEL: And the second margin?

MEI: Deposits. Table 11, using RateWatch rates in the connected markets where the bank has branches. Across every deposit type the sum is positive, and it's significant for three-month CDs. A disaster exposure one standard deviation above average raises the three-month CD rate by about 12 basis points, which is about a fifth of the residual variation in those rates. Short maturities move most, which fits a shock that lasts a year. Loan rates in those markets don't move, consistent with the zero quantity effect in core markets, though the authors say the loan-rate data are thin.

MIGUEL: So three margins. Cut lending where you're replaceable, sell what the GSEs will buy, and pay a bit more for short-term deposits.

MEI: And together they let a small bank with no access to national capital markets absorb a local shock while still lending more in total. The conclusion says that even small banks "effectively smooth shocks, even absent access to national or global capital markets."

## The numbers

MIGUEL: The numbers to remember.

MEI: 5,501 disaster counties, 146 billion dollars of damage, 2001 to 2010. Local mortgage lending peaks three percent above normal at six months, gone by twelve. Small banks, under two billion: minus 46 to minus 50 cents per dollar, significantly less than a full dollar. Larger banks: no detectable effect. Indicator model: ten percent lower originations in connected markets, pre-trend zero. Without Katrina: minus 30.5 instead of minus 31.1. Non-core markets: minus 38; core markets: plus 10 and insignificant. Low-share core markets: minus 36; high-share: minus 1. Non-jumbo retained: minus 88; non-jumbo sold: plus 54. Three-month CD rates: plus 12 basis points per standard deviation of exposure. And small banks were about 20 percent of mortgage credit in the sample, rising from 15 percent in 2006 to 29 percent by 2010.

## Limits

MIGUEL: What do the authors concede?

MEI: Several things, stated plainly. Power for large banks is low, so "larger banks don't react" really means "we can't see them react." The shocks are small relative to any bank with more than a few hundred branches. The two-billion cutoff is admittedly arbitrary, though one billion gives the same answer. Loan-rate results are underpowered. Deposit quantities are only measured once a year, so they can't confirm the deposit channel in volumes. And the loan-officer story for the timing is a conjecture, not a test.

MIGUEL: Is the demand in the disaster zone really demand? You said regulators push banks to lend.

MEI: The authors take that on in a short section near the end. Some of the extra lending may come from regulatory pressure, which means lending standards in the shocked area may loosen for a while. They say it doesn't matter for the result: the bank still has to fund those loans, whatever the standards. And the other way round, FEMA money and insurance payouts add local funding and reduce the need to borrow, so the fifty cents is the effect net of those offsetting flows. Without them it would be larger.

MIGUEL: Your pushes?

MEI: Three. First, the identification assumes credit demand in connected markets is unaffected by the disaster. The pre-trend test and the contiguity check support it, but a bank's connected markets are often in the same region, and regional shocks to demand are absorbed only if they hit all lenders in the county equally, which the county-month fixed effect assumes. Second, "a little less than fifty cents" is a within-bank number. It doesn't tell you what happens to the borrower in the non-core county, who may simply get a loan from someone else. The authors say as much, but it's easy to misread the headline as a credit crunch. Third, it's home-purchase mortgages at banks, 2002 to 2010, a period that includes the crisis and the collapse of private securitization. The GSE pressure valve looks very different for non-bank lenders and for business loans.

MIGUEL: And where did it go from here?

MEI: It became the standard reference for how disaster shocks travel through bank networks. The paper is the negative-shock twin of Gilje, Loutskina and Strahan's 2016 study, where banks that got a windfall from shale booms lent it out only where they had branches. Put the two together and you get a symmetric picture: windfalls flow to core markets, shortfalls are taken from non-core ones. Banks protect the franchise in both directions.

## Wrap-up: the recap

MIGUEL: Recap. One minute. The question?

MEI: When a natural disaster raises credit demand in some of a bank's counties, where does the bank find the money? Does it cut lending in its other markets, and if so, which ones?

MIGUEL: The method?

MEI: A bank-county-month panel of US mortgage originations from confidential HMDA, 2002 to 2010, matched to FEMA-declared disasters from SHELDUS. The shock is each bank's extra lending in disaster counties, spread over its unaffected connected counties, instrumented with property damage allocated by the bank's prior-year branch shares. County-by-month and bank-by-county fixed effects, twelve monthly lags, standard errors clustered by bank, plus splits by bank size, branch presence, market share, loan type and a deposit-rate test.

MIGUEL: Main takeaways?

MEI: One: small banks, under two billion in assets, cut lending in connected markets by 46 to 50 cents per extra dollar lent after a disaster; larger banks show no detectable response. Two: the cuts fall entirely on non-core markets, counties without a branch, and on low-share branch markets; high-share core markets are untouched. Three: banks soften the cut by selling more conforming loans to the GSEs, retained non-jumbo lending falls by 88 while sold lending rises by 54, and by raising short-term deposit rates about 12 basis points.

MIGUEL: And the conclusion?

MEI: Financially integrated banks move capital toward high-demand markets and away from the markets where their comparative advantage is smallest, so even small banks smooth local shocks, and the aggregate cost to connected markets is probably modest. The main limit is low power for large banks and the fact that the paper observes the bank's reallocation, not whether borrowers in the cut markets found credit elsewhere.

MIGUEL: And my takeaway: if your bank has no branch in your town, you're the first one they forget when it rains somewhere else.

MEI: Thanks for listening to The Finance and Economics Papers Podcast.

MIGUEL: See you next time. And remember: a good bank protects its core. Make sure you're in it.

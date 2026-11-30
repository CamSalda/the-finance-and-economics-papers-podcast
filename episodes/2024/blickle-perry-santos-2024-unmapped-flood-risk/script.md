# The Finance and Economics Papers Podcast: Off the Map. Blickle, Perry and Santos (2024) on Mortgage Lenders and Un-mapped Flood Risk

> **Open-source educational project.** The Finance and Economics Papers Podcast is a free, open-source initiative whose only
> goal is education: to create and spread knowledge about research in finance and economics. This episode is an independent,
> unofficial explanation of the paper below, written in our own words for teaching purposes. It is not affiliated
> with or endorsed by the authors or the publisher. The paper is not reproduced here: read the original at the
> DOI link. Short quotes are attributed to the authors. Scripts and audio are released under CC BY 4.0; the paper
> remains the property of its authors and publisher.

- **Paper:** Blickle, K. S., Perry, E., & Santos, J. A. C. (2024). Do mortgage lenders respond to flood risk? *Federal Reserve Bank of New York Staff Reports*, No. 1101.
- **Read the paper:** https://doi.org/10.59576/sr.1101
- **Topics:** Climate finance; flood risk; mortgage lending; household finance; banking; securitization; FEMA flood maps
- **Length:** 24 minutes
- **Hosts:** Mei (the guide) and Miguel (the student)

## Cold open

MEI: Welcome to The Finance and Economics Papers Podcast, where we discuss the papers that shaped finance and economics, to make reading them easier and more fun. I'm Mei.

MIGUEL: And I'm Miguel. I'm the one who asks the questions you're too embarrassed to ask in class.

MEI: Quick note before we start. This is an open-source, educational project. We explain published research in our own words, for learning only. We are not affiliated with the authors or the journal, and the best thing you can do after listening is read the original paper. The link is in the episode notes.

MEI: Today, a paper about houses that can flood but are not on the flood map, and whether the bank notices before the water does. Kristian Blickle, Evan Perry and João Santos, "Do mortgage lenders respond to flood risk?", Federal Reserve Bank of New York Staff Report number 1101, May 2024. About thirty pages of text plus tables.

MIGUEL: A Fed staff report. So this is the central bank checking whether banks are paying attention.

MEI: Here's the hook. In the United States, if your house is inside a FEMA flood zone, you must buy flood insurance to get a mortgage. In 2021, lenders wrote six hundred seventy-one thousand mortgages, worth two hundred five billion dollars, on homes that face comparable flood risk and sit outside any flood zone. No map, no insurance mandate. Of the riskiest one percent of American homes, more than a third are not on a flood map.

MIGUEL: So the map is wrong for a third of the worst houses. And the question is whether the banks know.

MEI: That's the question. Now the authors, all three at the New York Fed. Kristian Blickle did his PhD in finance at the University of St. Gallen in 2018 and joined the New York Fed that year. He works on banking, household finance and climate finance, with papers in the Journal of Finance and the Review of Financial Studies.

MIGUEL: And Santos?

MEI: João Santos is the senior figure. PhD in economics from Boston University in 1995, with Douglas Gale as his advisor, then the Cleveland Fed, the Bank for International Settlements, and since 2000 the New York Fed, where he rose to director of the Financial Intermediation Division. He co-edits the Journal of Financial Intermediation. Evan Perry was at the New York Fed as well.

MIGUEL: A bank supervisor writing about flood maps. That's a signal.

MEI: And one detail from the paper. Blickle and Santos had just written a companion piece on the unintended consequences of mandatory flood insurance. This one is the flip side: what happens where the mandate does not reach. Let's start with the maps.

## The problem

MIGUEL: Explain the maps to me like I've never seen one.

MEI: FEMA, the Federal Emergency Management Agency, publishes the National Flood Hazard Layer. It draws regions with at least a one percent chance of a severe flood in any year, the so-called 100-year flood zones. If your property is inside one and your mortgage is sold to Fannie Mae or Freddie Mac, you must carry flood insurance from the National Flood Insurance Program. There's also a 500-year zone, lower risk, no mandate, but a public signal. Everything else is blank.

MIGUEL: And the problem with the blank?

MEI: Two problems the paper names. First, maps are discrete and flood risk is continuous. The water doesn't stop at a line on a map. Second, maps go out of date as the climate and the built environment change. So there are homes with high modelled flood risk sitting in the blank space, with no insurance requirement and no warning label. The authors call them "un-mapped."

MIGUEL: Why does this matter beyond the homeowner getting wet?

MEI: Because the mortgage on that house is uninsured against the flood, and whoever holds the mortgage holds the risk. If nobody notices, the authors say, it could threaten not only homeowners but financial stability. And the housing literature suggests nobody is fully noticing. The paper cites Hino and Burke, who estimate that even inside FEMA zones homes are overvalued by 33 to 56 billion dollars, and Gourevitch and coauthors, who put the overvaluation across all US housing at 121 to 237 billion, with the worst cases just outside the official zones.

MIGUEL: So the houses are mispriced. The question is whether the loans are too.

MEI: Right. Most prior research looked at lender behavior inside the flood zones, where the mandate and the map do the work. This paper looks outside, where the lender has to find the risk by itself.

MIGUEL: Is there an argument about whether lenders care at all?

MEI: There's a real debate in the literature they cite. Keys and Mulder found that lenders in flood-exposed Florida hadn't changed denial rates or securitization between 2013 and 2018. Garbarino and Guin found UK banks didn't adjust after a major flood in England. On the other side, Keenan and Bradt found local lenders on the Gulf and Southeast coasts offloading risky mortgages through securitization, and Ouazad and Kahn found more securitization after hurricanes outside the flood zones. So the open question is: do lenders see risk the map doesn't show, and if so, what do they do with it?

## The setup

MIGUEL: The data. This is where the Fed badge matters, right?

MEI: It does. The core is confidential HMDA, the restricted version of the Home Mortgage Disclosure Act data that the Federal Reserve holds. The public version tells you the county or census tract. The confidential version has the property address, the applicant's credit score, exact dates, and precise loan amounts and property values. With the address, they geocode every application to latitude and longitude at six decimal places.

MIGUEL: Six decimals. That's centimeters.

MEI: Roughly. Then the second dataset: CoreLogic flood risk, a commercial product, for over 107 million US properties in 2021. CoreLogic runs hydrological models from storms to water levels, hydraulic models from water levels to flow, and damage functions from flow and the building's characteristics to expected damage. The headline number for each structure is the average annual loss, AAL: the expected flood damage per year as a share of the cost to rebuild the whole structure.

MIGUEL: So it's an actuarial number for each house, not a zone.

MEI: Exactly. They keep residential structures only, dropping sheds and garages so a tool shed's risk doesn't get pinned on the house. Third dataset: the FEMA flood map layer, a snapshot from early 2022 since the 2021 one is missing, and boundaries rarely change. Fourth, for a side analysis, CoreLogic's Multiple Listing Service data on actual closing prices of home sales.

MIGUEL: How do you glue a mortgage application to a CoreLogic property?

MEI: Nearest match by coordinates, with a distance filter that depends on density. In urban tracts the match must be within 250 meters; in rural tracts within a thousand, because parcels are bigger. In fact, two thirds of all applications match a CoreLogic property within 25 meters. Then every property is placed on the FEMA map to see whether it's in a 100-year zone, a 500-year zone, or neither.

MIGUEL: And now the definition. What is un-mapped?

MEI: Two flags. Just over 48 percent of properties have zero modelled flood risk. Among the ones with positive risk, take the upper half. That's the top 26 percent of all properties, and they call it high risk. A property is "un-mapped" if it is high risk and sits outside every FEMA zone and floodway. A property is "possibly un-mapped" if it has any positive risk and is outside every zone. Every un-mapped property is also possibly un-mapped, so in the regressions the two coefficients add up.

MIGUEL: Is the high-risk cutoff comparable to what's inside the zones?

MEI: That's the check they run. Over 93 percent of the properties inside 100-year zones fall into the high-risk group by this definition. So an un-mapped home faces risk comparable to a mapped one. The authors say it is reasonable for borrowers and lenders in these places to worry about flooding. And geographically, these homes are everywhere: along the coasts, along the Mississippi, and across much of the West. Figure 2 zooms into Baton Rouge, with red cells for high risk and no map.

MIGUEL: The sample?

MEI: New primary home-purchase applications, 2018 to 2021. No refinancing, no home improvement loans. Conforming loans only, meaning within the limit for sale to Fannie and Freddie, so every lender has the option to securitize. And only properties outside the 100- and 500-year zones, so the comparison is purely between blank-space homes with and without modelled risk. That leaves 13.7 million applications.

MIGUEL: Give me the average borrower.

MEI: Age 41, credit score 727, income ninety-eight thousand dollars. Property value three hundred thousand, loan amount two hundred forty-two thousand, so a loan-to-value of about 85. Interest rate 3.8 percent. 87 percent of applications are originated, and the rejection rate is 13 percent. 73 percent of originated loans are sold or securitized within the year. And the flags: 17 percent of properties are un-mapped, 47 percent possibly un-mapped.

MIGUEL: Thirteen percent rejected. That seems low for mortgages.

MEI: The authors flag it in a footnote. Once a lender approves, 96 percent of borrowers take the loan. And the approval rate is high because many applicants are "soft rejected" before they ever file a formal application. The loan officer says "don't bother" and nothing enters the data. So if a lender steers people away from flood-prone homes at that stage, this paper never sees it, which is one more reason they call their numbers a lower bound.

MIGUEL: Now the regression. Describe, don't recite.

MEI: One loan-level equation, four outcomes. On the left: was the loan originated, yes or no; the interest rate, for originated loans; the log of the property value the lender's appraiser assigned; and whether the loan was sold or securitized. On the right: the un-mapped and possibly un-mapped dummies, borrower controls for sex, ethnicity, race, credit score and income, and fixed effects. Quarter fixed effects always. Then they add the log loan amount, then county-by-quarter fixed effects, then the most demanding version: census tract fixed effects and lender fixed effects. Standard errors clustered by tract and by quarter.

MIGUEL: Translate the tract fixed effect.

MEI: A census tract is a neighborhood of a few thousand people. With a tract fixed effect, you compare two applicants in the same neighborhood, same quarter, same lender, with similar credit scores and incomes, where one house has modelled flood risk and the other doesn't. It's a very tight comparison. The authors warn it may be too tight: if lenders manage flood risk at the neighborhood level rather than house by house, the tract fixed effect absorbs the very thing you're looking for. So they show both.

## The mechanics: origination and rates

MIGUEL: Results. Do un-mapped homes get fewer mortgages?

MEI: Yes. Table 2, first column, quarter fixed effects only: possibly un-mapped lowers the chance of origination by about half a percentage point, and un-mapped adds another 0.44 points. So a high-risk, unmapped home is just under one percentage point less likely to get a loan, all else equal.

MIGUEL: One point, when the rejection rate is 13 percent.

MEI: Which is why the authors call it a large effect. Then the controls tighten. Add the loan amount: still about one point. Add county-by-quarter: about 0.4 points. Add tract and lender fixed effects: 0.2 points, still statistically significant at the one percent level, but much smaller.

MIGUEL: So within a neighborhood, the lender barely distinguishes. Across neighborhoods, it does.

MEI: That's their reading: banks take a region-level approach to flood risk. Any area with un-mapped risk is treated somewhat similarly, and borrowers there are a bit less likely to get a loan. Either way, the lender knows something the map doesn't say.

MIGUEL: Let me push on that. Couldn't the neighborhood effect just be that risky areas are poorer, or further from the city, and lenders reject more there for ordinary reasons?

MEI: The controls are meant to handle that: credit score, income, race, ethnicity, and county-by-quarter fixed effects before you ever get to tracts. And Figure 3 plots the un-mapped coefficients for every outcome side by side, from the loosest to the tightest specification. The pattern is the same everywhere: the effect shrinks as you add fixed effects, but it keeps its sign. The authors read the gap between the county and the tract versions as the difference between an area-level and a property-level approach to risk.

MIGUEL: Interest rates?

MEI: Table 3. With quarter fixed effects only, an un-mapped home pays about 2 basis points more. Two hundredths of a percentage point, on a rate near four percent. With tract fixed effects the effect shrinks to nothing and loses significance. The authors call the pricing result "somewhat inconclusive."

MIGUEL: Two basis points is nothing. If I were a bank worried about a flood, I'd charge more than that.

MEI: Hold that thought, because the interesting margin isn't the rate.

## The mechanics: prices, appraisals and equity

MIGUEL: Okay. Appraisals.

MEI: First the market, then the bank. Table 4 uses 28 million home sales from the listing data, outside the flood zones, and asks how closing prices relate to modelled risk. CoreLogic's risk score runs from 1 to 100. Each point of risk lowers the sale price by 183 dollars in the simplest version, and by over 380 dollars once you control for rooms, year built, waterfront, foreclosure status and county-by-quarter. Using the dummies with tract fixed effects, an un-mapped home sells for over 29,000 dollars less than a comparable home in the same tract. Almost 7 percent.

MIGUEL: So buyers already pay less for these homes. Maybe they know, maybe the bank's caution pushes prices down. The paper can't tell.

MEI: Right, and they say so. What they can look at is the bank's own number: the appraised value the lender uses in the decision. Table 5. An un-mapped property gets an appraisal up to 3.2 percent lower. And here is the key difference from the rate result: this effect survives the tract fixed effect. Two homes in the same neighborhood, same lender, same quarter, and the one with modelled flood risk is appraised 3.2 percent lower.

MIGUEL: Why does the appraisal see the house when the approval and the rate only see the neighborhood?

MEI: The authors' answer is that appraisals are done case by case. An assessor visits the property, knows exactly where it stands, and can use property-level information in a way that a bank's risk management desk, working at the level of areas, might not.

MIGUEL: And if the appraisal falls more than the price?

MEI: Then the borrower has to bring more cash. Table 6 works at the tract-quarter level, because they can't match sale prices to individual mortgages for confidentiality reasons. Appraised values track closing prices closely, but in tracts where most homes are un-mapped, the gap between value and price widens, and widens more for expensive homes. The ratio of closing price to loan amount rises by 1.6 percentage points. The borrower posts more equity, and the lender's exposure, the loan-to-value, falls. That is a risk mitigant the rate table never showed you.

MIGUEL: So the bank doesn't say no and doesn't charge you. It just lends you a bit less against the same house.

MEI: That's the abstract's phrase: higher rates for lower LTV loans, and the lower LTV is the bigger part.

## The mechanics: securitization and who does what

MIGUEL: Next margin. Selling the loan.

MEI: Table 7. Remember 73 percent of these conforming loans leave the lender's balance sheet anyway. On top of that, loans on possibly un-mapped and un-mapped homes are up to 1.2 percentage points more likely to be sold or securitized. With tract fixed effects, only the un-mapped flag survives, at about 0.1 point. Sales and securitization are lumped together because many non-banks first sell to a sister company that then securitizes.

MIGUEL: Small again.

MEI: Small, but the direction matters: the lender is more likely to pass flood risk on to someone else, and the appendix shows the same for pure securitization to Fannie and Freddie. Now, who is doing what? Section 6 splits lenders into three types. Large banks: the eight holding companies in the Fed's LISCC supervisory program, JPMorgan, Bank of America, Citi, Wells Fargo, Goldman, Morgan Stanley, BNY Mellon and State Street. Local banks: a lender-county pair where at least 40 percent of the lender's originations are in that one county. Non-banks: anything that is not a bank or credit union, including the online mortgage companies.

MIGUEL: Let me guess. Local banks know the terrain and avoid the risky houses.

MEI: The opposite. Table 8: local banks are significantly more willing to lend on un-mapped homes, with the largest positive interaction of the three. Non-banks also lend more, enough to roughly cancel the baseline aversion, so they look indifferent to the risk. Large banks are the most averse, though the authors note that coefficient isn't always stable.

MIGUEL: So the small local bank is the one holding the flood risk?

MEI: Table 9 says no. Local banks and non-banks are also the most aggressive at selling or securitizing those exact loans. Non-banks sell more even within a tract, so they distinguish house by house. Local banks sell more at the area level. Large banks are the least likely to sell them. The authors' reading: the small lenders' willingness to keep lending is "not a consequence of being unaware of risks, but rather a business model decision." Originate, then offload.

MIGUEL: Which means the risk ends up with Fannie, Freddie, or whoever buys the loan.

MEI: And the paper says that should concern supervisors. The appendix adds two wrinkles. Lenders are less averse in high-income tracts and with high-score borrowers. And for jumbo loans, the big ones that can't be sold to Fannie and Freddie, the effects are much weaker and vanish with tract fixed effects, even though those loans stay on the bank's books. The authors' explanation: jumbo borrowers earn about three and a half times as much, so the bank trusts them to survive a flood even uninsured.

## The numbers

MIGUEL: Numbers to remember.

MEI: 13.7 million applications, 2018 to 2021, conforming, outside every flood zone. 17 percent un-mapped, 47 percent possibly un-mapped. Origination: about one percentage point less likely in the baseline, 0.2 points within tract and lender, against a 13 percent rejection rate. Interest rate: up to 2 basis points, zero within tract. Appraised value: 3.2 percent lower, and that one survives within tract. Closing prices: about 7 percent lower, over 29,000 dollars. Equity: price-to-loan ratio up 1.6 points. Sold or securitized: up to 1.2 points more, on a 73 percent base. Local banks and non-banks lend more and sell more; large banks lend less and sell less. And the 2021 headline: 671,000 mortgages, 205 billion dollars, on un-mapped homes.

## Limits

MIGUEL: What do the authors concede?

MEI: Several things, quite openly. One: they don't know what flood information lenders actually had. They assume lenders could see something like the CoreLogic data. Two: the flood risk is a 2021 snapshot applied to 2018 through 2021, so risk is assumed constant, and lenders may be credited with knowledge they didn't have at the time. For both reasons they call their estimates a lower bound on the true response. Three, in their own words, "without the gift of perfect foresight" they cannot say whether the mitigation is enough. Lenders are reacting; whether they react enough, nobody knows until it floods.

MIGUEL: And what would you add?

MEI: Three things. First, it's a cross-section. The identification is: same neighborhood, similar borrower, different modelled risk. There's no shock and no before-and-after, so what you learn is that lending outcomes correlate with modelled risk, conditional on a lot. Second, the price result and the appraisal result come from two datasets that can't be linked at the property level, so the equity argument is built at the tract-quarter level. Third, the effects are small, and the paper's own story is that the big action is in appraisals and in who ends up holding the loan, not in the approve-or-deny decision.

MIGUEL: Is small good news or bad news?

MEI: Both readings are in the paper. Good news: lenders are not blind. They see risk the map doesn't show and they respond on several margins. Bad news: the response is modest, it's concentrated at the area level, and the lenders most willing to write these loans are the ones most eager to pass them on. If the maps are wrong for a third of the riskiest homes, somebody is holding two hundred billion dollars of mortgages on them, and it isn't always the lender who signed.

## Wrap-up: the recap

MIGUEL: Recap time. One minute. The question?

MEI: Do mortgage lenders respond to flood risk that FEMA's maps don't show? And if they do, through which margin: refusing loans, pricing them, appraising the collateral lower, or selling the loans on?

MIGUEL: The method?

MEI: Confidential HMDA with property addresses for 2018 to 2021, matched to CoreLogic's property-level average annual flood loss and to FEMA's flood maps. 13.7 million conforming home-purchase applications on homes outside every flood zone. A loan-level regression of each outcome on an un-mapped flag, with borrower controls and quarter, county, tract and lender fixed effects, plus a tract-level comparison of appraisals to closing prices.

MIGUEL: Main takeaways?

MEI: One: un-mapped homes are about one percentage point less likely to get a mortgage, 0.2 points within the same tract and lender. Two: rates barely move, two basis points at most, but appraisals fall 3.2 percent even within tract, more than prices, so borrowers post more equity. Three: lenders are up to 1.2 points more likely to sell or securitize these loans, and it's local banks and non-banks who keep lending and then pass the risk on, while large banks pull back.

MIGUEL: And the conclusion?

MEI: Lenders are aware of flood risk outside the official zones and manage it through origination, valuation and loan sales rather than price. The main limit is that the risk data is a 2021 snapshot and the authors can't see what lenders actually knew, so the estimates are a lower bound, and the design is a cross-section with no shock.

MIGUEL: And my takeaway: the map says you're dry. The appraiser says bring a bigger down payment.

MEI: Thanks for listening to The Finance and Economics Papers Podcast.

MIGUEL: See you next time. And remember: if the bank wants more equity than usual, maybe check what's upstream.

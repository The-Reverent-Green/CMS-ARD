# System level architecture 
## Context and Problem Statement
Before a system can fundamentally be built an architecture must be established.

To kmnow what is an appropriate architecture scale, flexibility 

## Performance
Performance can be ignored so long as it doesn't affect the other NFRs (specifically Scalability, Usability & Availability).
This can be ad hoc tested or tested subjectively by inperson use of the system.
## Scalability
### What proportion of the customer base will complain?
My take away from [taglab](https://taglab.net/marketing-metrics/customer-complaint-rate/) is that ~2% of customers complain in financial industries for the likely worst case scenario and ~0.5% in the best case scenario.
Therefore, based on the figure from the [barclays investor update](https://home.barclays/investor-update-2024/)



**Summary**
- On average, ~11.1% of customers complain, based on cross-industry academic research.  [ResearchGate](https://www.researchgate.net/publication/342391869_Turning_Complaining_Customers_into_Loyal_Customers_Moderators_of_the_Complaint_Handling-Customer_Loyalty_Relationship)

- Some industries (per benchmarks) have much lower complaint rates (e.g., financial services ~0.5–1.5%, healthcare ~0.5–1%). [taglab](https://taglab.net/marketing-metrics/customer-complaint-rate/)

- In telecom (UK example), 14% of mobile customers had a reason to complain. [ofcom](https://www.ofcom.org.uk/siteassets/resources/documents/phones-telecoms-and-internet/comparing-service-quality/2025/comparing-customer-service-report-2025.pdf?v=397528)
"""
Though this excerpt was useful, these figures were somewhat missleading.
Variance per company is large.

**Vodafone**
"Vodafone and Three are the third and fourth-largest mobile network operators in the United Kingdom, with approximately 29 million subscribers combined."[wikipedia](https://en.wikipedia.org/wiki/VodafoneThree)
[Ofcom Comparing Service Quality](https://www.ofcom.org.uk/siteassets/resources/documents/phones-telecoms-and-internet/comparing-service-quality/2019/comparing-service-quality-2019.pdf?v=325191)


**Ryanair**
"Ryanair...[at the top of the list]...with 33,320 complaints."[Ryanair, easyJet and BA top list of most complained about airlines](https://www.aviationbusinessnews.com/industry-news/ryanair-easyjet-and-ba-top-list-of-most-complained-about-airlines/)


### How many complaints will this system recieve?
While daily average can be calculated with relative precision worst day of the year is impossible. For that reason a 3x the daily average will be considered the worst day of the year in terms of volume for the system.

It's also import to note that number of complaints ≠ system traffic; many users may only get 1/2 way through then give up, or simply read the FAQ and find a solution to their issue.
Therefore we should assume calculations below are a healthy lower bound, and we should also assume that static content on the system will get far more requests.

#### Results for immediate scale
**Raynair**
33320/365 = 92 ~100 daily

**Barclays**
Best case scenario
(20,000,000 * 0.5%)/365 = 274 daily

Worst case scenario
(20,000,000 * 2%)/365 = 1096 ~1k daily

**Vodafone**
(29000000 * 12%)/365 = 9534 ~10k daily


**overall**
Most volumous day of the year: 9534 * 3 = ~30k
Average day: 10-15k depending on number of tentant clients.

#### Considering growth
A reasonable speculative estimate for growth is 7% in line with the stock market.
However, PwC give a more specific outlook on the matter.
"The telecoms industry is growing—slowly.

The Global Telecom Outlook 2024-2028 shows that the sector’s total service revenue across fixed and mobile rose 4.3% in 2023"(https://www.pwc.com/gx/en/industries/tmt/telecom-outlook-perspectives.html)
Revenue growth isn't correlated 1-1 to user growth but does give a reasonable estimate.

It is much harder to give reliable estimates for growth if new clients are onboarded without discussing directly with ABC.
Therefore, 5% growth per year is the actual current benchmark even though realistically onboarding additional clients could theoretically raise this figure up orders of magnitude (like 10% as the brief mentions). 



## Considered architectures
Currently Microservices is the chosen architecture because each service can scale independantly.
Monolith was considered but scales inefficiently and syncing data between instances becomes challenging.
A modular monolith approach is also ideal for PoC but fundamentally suffers the same limitation as a standard monolith in deployment but does allow easier transition to SOA.
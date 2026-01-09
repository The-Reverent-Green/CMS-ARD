# Email server technology choice
## Context and Problem Statement

The CMS needs to send various emails to consumers to inform them on the status of their complaint and for correspondence between the consumer and the help desk agent.

## Decision Drivers

* The system **needs** tol be able to handle 1-way and 2-way email correspondence
* This is an academic project paid solutions are prohibited

## Considered Options

* AWS SES
    Good because, easily scalable
    Good because, cheap af 
    Good because, max volume 50M
    Good because, built in reputation management
* SendGrid
    Good because, fast setup
    Good because, good analytics & easy export to CSV
    Bad because, max volume: 2.5M
* Gmail workspace
    Good because, automagic "phishing and spam protection that blocks more than 99.9% of attacks"
    Good because, offers "Video meetings with inBad because,domain live streaming, 1,000 participants"
    Bad because, Max volume not stated
    Good because, many more features (too many to list)
    Bad because, costs are per user not


## Decision Outcome 
Chosen option: AWS SES, because above all other reasons it was the only service that offered the volume that meets the system's needs.

## Consequences
* Good, because built in reputation management means emails won't go to consumers' spam folder
* Good, because really cheap "pay $0.10 for every 1,000 emails you send or receive" calculates to $279/month (see more info for calculation)
* Neutral, support quality varies dependant on plan. This could be bad for earlier in the system's lifecyle since a cheaper plan is more cost effective but this would be offset later as the highest tier is likely needed in the long run. to clarify, it's a temporary issue.
* Good, because can definitely handle the volume we need even on the busiest month
* Bad, because no advanced analytics on email deliverability.

## Pros and Cons of the Options
### Google Workspace
* Good, because it handles multiple channels for recieving complaints.
* Good, because it has strong security features including 2-step verification for employees.
* Bad, because £14.72 ~~£18.40~~ /user/month 
Example calculation, Ryanair would likely have ~100 helpdesk agents Thats £14.72 * 100 * 12 = £17,664/year just to host this client - thats not scalable for vodafone with 6 times the complaint volume of Ryanair. £105,984/yr cost for ABC ltd to absorb.
### Sendgrid
Good, because it's fast to set up
Good, because it has good analytics and export which allows ABC ltd and client company to improve the emails sent out to customers
Bad, because it can't handle the necessary volume. Sendgrid's largest package allows 2.5 million emails/month but ABC ltd needs ~10 million/month with additional flexibility.


# More Information
Calculation of average daily emails (15,000 emails) see "20251122 - system level architecture.md"

The average email chain is estimated to be ~6
    Email 1: "New complaint lodged" from system to help desk agent
    Email 2: "Confirmation of lodged complaint" to consumer
    Email 3: Helpdesk agent to consumer to clarify details if needed.
    Email 4: Response from consumer
    Email 5: "There's been and update to you complaint"
    Email 6: System to consumer "Complaint resolved" & request for feedback from consumer (link to form).



AWS SES price 
$0.1/1000 * 15,000emails * 31days * 6emails = $279
# ADR Log


### Multichannel support plan

#### Context and Problem Statement
As one of the functional requirements multi-channel support is listed, including: 24/7 web access, mobile app, telephony in standard operating hours.

#### Decision Drivers

* Is a functional requirement
* multiple channels = multiplied complexity in this specific domain of the system
* each has different requirements

#### Considered Options

* Implement/Integrate all immediately
* Build only web access for PoC, mobile app later, leave telephony as external system used by consumers and agents.
* Build web access for PoC, then mobile app, and then integrate telephony internally later.

#### Decision Outcome
Chosen option: 
"Build only web access for PoC, 
mobile app later, 
leave telephony as external system used by consumers and agents.", 

because web access successfully demonstrates the systems capabililties without the added complexity of mobile app integration.
Internal integration of telephony could be beneficial if negotiations with a client such as vodafone make business sense (i.e. an exchange of services that lower costs and improve telephony quality).

#### Consequences
* Great, because ABC gets demonstrated functioning of the system without the extra workload for the PoC.
* Good, because can show extensibility of the system.
* Bad, because lacks proof of multichannel capability to investors.
* Bad, can't test multi-channel functionality before going to market.

Acme Cloud Services, lifecycle notes

Our CRM field is called Lifecycle Stage. Stages in order: Subscriber, Lead, MQL, SQL, Opportunity, Client.

Subscriber: someone who signed up for the newsletter. Owned by Marketing.

Lead: a person who has given us their details on a form. A record becomes a Lead on form submission.
Owned by Marketing.

MQL: a record becomes an MQL when the lead reaches 50 points. It leaves the stage when Sales accepts or
rejects it within 2 days. Owned by Marketing.

SQL: a lead Sales has accepted. A record becomes an SQL when Sales accepts the MQL. It leaves the stage
when a deal is created. Owned by Sales.

Opportunity: a record becomes an Opportunity when a deal is created. It leaves the stage when the deal is
closed won or lost. Owned by Sales.

Client: an account with a signed contract. A record becomes a Client when a deal is closed won. Owned by
Client Success.

Records do not move backward except by a RevOps request. Disqualified records stay in Lead with a
disqualified flag.

# Lead routing notes, Northwind Software

Owner field: Lead Owner.

Rules run in this order. The first rule that matches wins.

1. Named accounts. Condition: the lead's company is on the named account list. Assign to: the account's assigned rep.
2. Enterprise. Condition: the company has 1,000 or more employees. Assign to: Enterprise team. Method: round robin.
3. Mid-market. Condition: the company has 100 to 999 employees. Assign to: Mid-market team. Method: round robin.
4. Small business. Condition: the company has fewer than 100 employees. Assign to: Inbound team. Method: round robin.

Leads that match no rule go to Dana Cole.
A lead not worked within 2 business days is reassigned to the next rep in the team.
Leads with no owner sit in the Unassigned queue until the ops lead clears it on Fridays.

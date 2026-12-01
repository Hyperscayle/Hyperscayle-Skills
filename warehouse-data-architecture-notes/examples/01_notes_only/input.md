Fernhill Retail data notes

Fernhill Retail runs its go-to-market reporting from one warehouse.
Snowflake holds all go-to-market data.
Data comes from the CRM, the billing system and the product database.
A managed connector loads the CRM every night.
Tables are shaped with dbt models into account and pipeline tables.
Account health scores are written back to the CRM.
Analytics and RevOps can read the warehouse. Only the data team can change it.
The data team owns the warehouse. RevOps owns the syncs.
Still to do: document the billing table rules.
We sync Companies, Contacts and Deals.

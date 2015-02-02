## Proposed MongoDB Data Model v0.4

![Proposed MongoDB Data Model v0.4](http://i.imgur.com/GCkOGfz.png)

## Changes:
* Added party, office, distict, and place to Party. Removed committee_type. 
* Added count, house_district, senate_district, and organization_type to Payee and Contributor.

### Collections
* Contributor - Full information for a Contributor on a Contribution type transaction (also a receipt?)
* Party - Candidate/Committee info with yearly meta data
* Payee - Full information for a Payee on an expenditure
* Transaction - Receipt/Contributor/Expenditure info
* District - Collection of districts with meta data (may also need Geodata).

## Proposed MongoDB Data Model v0.3

![Proposed MongoDB Data Model v0.3](http://i.imgur.com/xXzQiiU.png)

Changes: 
* Added District collection
* Added transaction_id to Transactions, and made _id a generated id that will be unique.

### Collections
* Contributor - Full information for a Contributor on a Contribution type transaction (also a receipt?)
* Party - Candidate/Committee info with yearly meta data
* Payee - Full information for a Payee on an expenditure
* Transaction - Receipt/Contributor/Expenditure info
* District - Collection of districts with meta data (may also need Geodata).

***

## Proposed MongoDB Data Model v0.2

![Proposed MongoDB Data Model v0.2](http://i.imgur.com/b6j6aS4.png)

Changes: 
* Financier has been split into explicit Payee/Contributor. This is based on the assumption that it seems unlikely that a contributor is also a payee (although this could prove to be an interesting case we might want to revisit). 
* 'meta' added to Party table. This should be a json object that uses the year as a key and aggregates meta data such as total contributions, expenditures etc. This would be a post data insert style task.
* 'party_name' and 'other_name' added to Transaction, since the party name and other name (Payee/Contributor) would provided additional useful information if doing bulk analysis of transactions.
* 'geo_data' added to Contributor, Payee, and Transaction. This would be a pre-insert task that would convert the input address to a latitude and longitude and store it in an array (or some format that's convenient). The transaction geo_data would come from the Contributor/Payee. 

### Collections
* Contributor - Full information for a Contributor on a Contribution type transaction (also a receipt?)
* Party - Candidate/Committee info with yearly meta data
* Payee - Full information for a Payee on an expenditure
* Transaction - Receipt/Contributor/Expenditure info

***

## Proposed MongoDB Data Model v0.1

![Proposed Data Model v0.1](http://i.imgur.com/iege7D2.jpg)

Basically, three main collections:
Party - Candidate/Committee info
Financier - Payee/Contributor specific info
Transaction - Receipt/Contributor/Expenditure info

Pros - Easy to get all transactions for a single Candidate/Committee or a Financier (Contributor/Payee). Cons - Requires additional transactions to find detailed payee/contributor info from individual transactions. 

Based on this, I'd opt to add some additional information into transactions, such as the Candidate/Committee name and the Financier's Name in order to provide more useful information if we want a transaction driven data model.
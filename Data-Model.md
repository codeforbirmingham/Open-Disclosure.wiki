## Proposed Data Model v0.5
Here is the current state of the data model, which the files in data/import should match. A dash before a field means it's optional. With the exceptions of coordinate data, _id values, _API_timestamp values, and in_state values, everything is a string.

### Party Collection
* **_API_status**: status code from Google Civic Info API
* **_id**: orgID
* **name**: CandidateName/CommitteeName, tidied up a bit
* **type**: PAC|Candidate
* -**_API_timestamp**: Unix timestamp for when the API data was received (int)
* -**ocdID**: Open Civic Data identifier
* -**status**: Active|Dissolved
* -**party**: "Democrat" or "Republican" for example
* -**office**: "State Representative" or "Sheriff" for example
* -**district**: "House District 77" or "4th Judicial Circuit" for example
* -**place**: (??)
* -**phone**: Official phone number
* -**email**: Official email address
* -**url**: Official website
* -**photoURL**: a URL for a photo of them
* -**facebookID**: facebook.com ID
* -**twitterID**: twitter.com handle

### Payee Collection
* **_API_status**: status code from Google Geocoding API
* **_id**: generated UUID
* **name**: LastName FirstName MI Suffix (or just the organization name)
* **address**: Street Address, City, State Zip, Country (in most cases)
* **ExpenditureIDs**: provided ID values for the transactions to this payee
* -**_API_timestamp**: Unix timestamp for when the API data was received (int)
* -**organization_type**: "Individual" or "PAC" for example
* -**geo_data**: [latitude, longitude]
* -**county**: County Name
* -**house_district**: House District #
* -**senate_district**: Senate District #
* -**in_state**: 0|1 (Is the address in Alabama?)

### Contributor Collection
* **_API_status**: status code from Google Geocoding API
* **_id**: generated UUID
* **name**: LastName FirstName MI Suffix (or just the organization name)
* **address**: Street Address, City, State Zip, Country (in most cases)
* **InKindContributionIDs**|**ContributionIDs**|**ReceiptIDs**: provided ID values for transactions from this contributor
* -**_API_timestamp**: Unix timestamp for when the API data was received (int)
* -**organization_type**: "Individual" or "PAC" for example
* -**geo_data**: [latitude, longitude]
* -**county**: County Name
* -**house_district**: House District #
* -**senate_district**: Senate District #
* -**in_state**: 0|1 (Is the address in Alabama?)

### Transaction Collection
* **type**: Expenditure|Contribution|Receipt
* **transaction_type**: "Cash (Itemized)" for example
* **party_id**: orgID
* **party_name**: Candidate Name or Committee Name, tidied up a bit
* **party_type**: PAC|Candidate
* **contributor_id**|**payee_id**: the _id for that contributor or payee
* **amount**: the cash value of the transaction (occasionally negative for some reason)
* **filed_date**: MM/DD/YYYY
* **transaction_id**: InKindContributionID/ContributionID/ExpenditureID/ReceiptID
* **amended**: Y|N
* -**explanation**: "Bank Fee" for example (only for Expenditures)
* -**purpose**: "Food" for example (only for Expenditures)
* -**source_type**: "Individual" for example (not for Expenditures)
* -**name**: LastName FirstName MI Suffix or the organization name
* -**inkind_nature**: Nature Of In-Kind Contribution ("Administrative" for example) 
* -**endorsers**: For Receipts, sometimes a list of endorsers is available

### District Collection
* **name**: Name of the district
* **ocdID**: OpenCivicData Identifier (from [here](https://github.com/opencivicdata/ocd-division-ids))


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
![Proposed Data Model v0.1](http://i.imgur.com/iege7D2.jpg)

## Proposed MongoDB Data Model v0.1

Basically, three main collections:
Party - Candidate/Committee info
Financier - Payee/Contributor specific info
Transaction - Receipt/Contributor/Expenditure info

Pros - Easy to get all transactions for a single Candidate/Committee or a Financier (Contributor/Payee). Cons - Requires additional transactions to find detailed payee/contributor info from individual transactions. 

Based on this, I'd opt to add some additional information into transactions, such as the Candidate/Committee name and the Financier's Name in order to provide more useful information if we want a transaction driven data model.
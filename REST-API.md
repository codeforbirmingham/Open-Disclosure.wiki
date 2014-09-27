//TODO: REST API Documentation

# Rest API
**You can view auto generated documentation at /api/docs**

**All API calls must be prefixed by the api,
and year.**

_ex: /api/2014/organizations_

## Getting Organization Data ##

### Organizations need either an id, or a specification of committees or candidates.###
###This is specified by the REST API call. ###

**GET /api/:year/organizations/candidates/**

 _-> Get a list of candidate ids_

**GET /api/:year/organizations/committees/**

 _-> Get a list of committee ids_

**GET /api/:year/organizations/:ids**

 _-> Get an organization object with the data for id_

You can optionally specify to receive a features list.

**GET /api/:year/organizations/candidates/featured**

 _-> Get featured candidate organizations objects_

This can also apply to committees.

**GET /api/:year/organizations/committees/featured**

 _-> Get features committee organization objects_

This can be done even more generally to get a list of featured organizations of both types.

**GET /api/:year/organizations/featured**

 _-> Get a list of featured organizations_

The concept from before can be generalized to get a list of all organization ids.

**GET /api/:year/organizations/**

 _-> Get a list of organizations_

If you'd like data for an organization by id...

**GET /api/:year/organizations/:id/**

 _-> Get organization information by id_

Now we can get to the more interesting bits of data.

With the following call you can get a list of contributors to an organization by its id.

**GET /api/:year/organizations/:id/contributors**

 _-> Get list of contributors to an organization by id_

Similarly, this can be done to get a list of payees rather than contributors.

**GET /api/:year/organizations/:id/payees**

 _-> Get a list of payees to an organization by id_

If you want to get a list of transactions from an organization...

**GET /api/:year/organizations/:id/transactions**

 _-> Get a list of transactions to and from an organization_

Sometimes you might like to refine the transactions to a specific type.

**GET /api/:year/organizations/:id/transactions/:type**

 _-> Get a list of transactions to and from an organization by a specific type_

We will go more in-depth on transactions in a bit.

## Getting Payee Information ##

There is only one call related to payees directly.

**GET /api/:year/payees**

 _-> Get a list of payees_

## Getting Transaction Data ##

**Transactions are organized into types.**

**The four possible types are cash, inkind, receipt, and expenditure.**

To get a list of transactions by type...

**GET /api/:year/transactions/type/:type**

 _-> Get a list of all transactions by type_

You can also get transaction information by id.

**GET /api/:year/transactions/:id**

 _-> Get transaction information by id_

Applying the listing concept from earlier you can also get a list of all transactions.

**GET /api/:year/transactions/**

 _-> Get a list of all transactions_



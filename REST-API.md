//TODO: REST API Documentation

# Rest API
**You can view auto generated documentation at /api/docs**

**All API calls must be prefixed by the api,
year, and version number.**

_ex: /api/v1/2014/organizations_

## Getting Organization Data ##

### Organizations need either an id, or a specification of committees or candidates.###
###This is specified by the REST API call. ###

**GET /api/v1/:year/organizations/candidates/**

 _-> Get a list of candidate ids_

**GET /api/v1/:year/organizations/committees/**

 _-> Get a list of committee ids_

**GET /api/v1/:year/organizations/:ids**

 _-> Get an organization object with the data for id_

You can optionally specify to receive a features list.

**GET /api/v1/:year/organizations/candidate/featured**

 _-> Get featured Organizations objects_

## Getting Transaction Data


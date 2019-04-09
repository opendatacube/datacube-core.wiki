## Overview
Brief paragraph on what the proposal is.

### Proposed By
* Robert Woodcock (CSIRO)

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation
With multiple ODC deployments now underway there are often good collaborative and data sharing reasons to have access to multiple ODC instances. In addition, there is often private data and shared data, and the need to save your own results as a data cube. This leads to general requirement for multiple database support in the ODC code.


## Proposal
The idea will be to add support for multiple databases to be specified and used by the ODC API, in the database.conf file, dc.load() and the prototype dc.save(). By default the ODC code would behave in exactly the same way, simply iterating over all specified databases to search for the appropriate product and then directing calls to that database in order to retrieve data. Initially this would support a 1 to 1 mapping of product to database - that is, no duplication of product name and thus no merging of the products from across the databases.

_Q_: isn't this already possible with multiple `Datacube` instances?

WIP: More details are required, I just made a start...

## Feedback

## Voting

## Enhancement Proposal Team
*  One Individual

## Links



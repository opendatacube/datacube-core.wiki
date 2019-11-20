# Attendees
* [ ] Luigi di Fraia (Catapult SA)
* [ ] Federica Moscato (Catapult SA)
* [X] Robert Woodcock (CSIRO)
* [ ] Syed Rizvi (AMA)
* [X] Paul Haesler (CSIRO)
* [X] Kirill Kouzoubov (GA)
* [X] Alex Leith (GA)
* [ ] Randall Sunne (USGS)
* [X] Tony Butzer (USGS)
* [ ] Andrew Cherry (AMA)
* [ ] John Rattz (AMA) (For Syed)
* [ ] Chris Morgan (FrontierSI)
* [X] George Dyke (Symbios)

## Apologies
* Peter Wang (CSIRO)

# Minutes
See [Google Drive document](https://docs.google.com/document/d/1wsBxjjKfiQsFL7IjrHw78lJlS-42Tb-c60Bq04hT2j4/edit#heading=h.xjui43qbmdus).

# Agenda
* Welcome
* Previous Actions
* State of the Cube
    * CSIRO
      * CSIRO data-pipelines (live ingester):
        * Moving to real time operation with automation to come.
      * CSIRO EASI CI/CD (with AMA)
        * Trial of Jenkins X - aborted very early. Inconsistent and unclear documentation. To early days for serious use (both Tekton Pipelines and Jenkins X in Beta).
        * Moving to CSIRO Corporate IT blessed (and funded) Cloud and CI/CD regime. Moving repos to Azure DevOps and Terraform processes to Terraform Cloud. CD environment - Either Weave Flux of Argo CD inconsideration but it turns out they are being merged into a single product Argo Flux but to early to use. CSIRO is investigating Argo Workflows and Events for the data-pipelines and other work so will give Argo CD a try (GA already uses Flux). A bit of experience with both might be handy for ODC down the track when Argo Flux comes out.
    * Catapult
    * GA
        * So much work on DE Africa including 180,000 scenes COGged, FCed and WOFSed, then geomedian was created too
        * Ran ODC workshop at FOSS4G SotM Oceania in Wellington
        * Working on Collection Upgrade (GA's one)
        * Also looking into Docker re-design
        * Pushing on with Bug Squash Days, email went out. Aiming for 10-11 Dec
        * Will commence work on ODC Hackathon very soon
    * USGS
    * AMA
    * FrontierSI
* Enhancement Proposals
    * New Proposals
    * Committed Proposals
    * [Enhancement Wiki](https://github.com/opendatacube/datacube-core/wiki/enhancement-proposals)
* ODC Versions
    * v1.8
    * v2.0
* Update on Bug Squash, Hack (Alex)
* Other Business
    * ODC SC List updates ([action](https://github.com/opendatacube/governance/projects/1#card-25531345), [list](https://github.com/orgs/opendatacube/teams/odc-steering-council/members)) (George)
* Next Meeting and Close
    * Date

# Actions
See the [action tracking project](https://github.com/opendatacube/governance/projects/1).
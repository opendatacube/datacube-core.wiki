# Attendees
* [x] Andrew Cherry (Chair)
* [x] Kirill Kouzoubov (GA)
* [ ] Alex Leith (GA)
* [x] Luigi Di Fraia (Catapult)
* [x] Peter Wang (Data61)
* [x] Rob Woodcock (CSIRO)
* [ ] Syed Rizvi (AMA)
* [x] Tony Butzer (USGS)
* [x] George Dyke (Symbios)

## Apologies
* Alex Leith (GA)
* Syed Rizvi (AMA)

# Minutes
See [Google Drive document](https://docs.google.com/document/d/1mV-E12Uato183C_NR5fJCLO7RbKvBBhLDtMcXgotoZo/edit#).

# Agenda
* Welcome
* Previous Actions
    * See below
* ODC Project Code of Conduct (Alex L)
* [ODC AWS EKS k8s cluster](https://github.com/opendatacube/datacube-k8s-eks) release v0.5 milestone
    * SC confirm ODC supported feature set
    * Project board for [0.5](https://github.com/opendatacube/datacube-k8s-eks/projects/1) 
* Enhancement Proposals
    * Clean up:
       * Duplicate process - delete one or both of:
          * [enhancement-proposal repo](https://github.com/opendatacube/enhancement-proposals)
          * [datacube-core Wiki Enhancement Proposals](https://github.com/opendatacube/datacube-core/wiki/enhancement-proposals)
          * and alternate just use Issues flagged as enhancement proposal against each repository (this can also be supported by automation to remove stale issues not seeing any action).
    * New Proposals
        * [ODC-EP01 Add Support for 3D Datasets](https://github.com/opendatacube/datacube-core/wiki/ODC-EP-001---Add-Support-for-3D-Datasets)
        * [ODC-EP02 Support for multiple databases](https://github.com/opendatacube/datacube-core/wiki/ODC-EP-002---Support-for-multiple-DC-databases)
        * [ODC datacube-core v2.0](https://github.com/opendatacube/datacube-core/wiki/ODC-EP-003---Replace-the-ODC-Index-and-Internal-Database-API) 
    * Committed Proposals
* State of the Cube Highlights
    * CSIRO
        - Working with GA and FrontierSI on the Jupyterhub/K8s/EKS implementation on github and CSIRO deployment.
            - Now available for authorised users at https://hub.easi-eo.solutions.
            - Dask is supported. Hit a few issues with parallel IO at scale swamping `coredns`. Manifests as connection resets in the Dask worker logs. `dns-autoscaler` resolves the issue by increasing the number of `coredns` replicas in proportion to worker node/core count (not CPU load Since that isn’t the issue). A PR is being developed to add this option to the opendatacube/datacube-k8s-eks repository.
            - Borrowed quite a few ideas from Pangeo. Not surprisingly the components add together well though we don’t have support for Pangeo binder (yet).
            - Next steps: integrate with CSIRO Live Ingester and ODC/GA indexing components, add datacube-ows.
         - Continuing work on CSIRO Live Ingester:
            - Supporting Appeears (MODIS), Espa (LS 5/7/8), Sara (S 1/2) 
            - Working through supporting ingest of Geotiffs with GCP
            - Three Workflow types (Order & Ingest, Ingest only, Order only)
    * Catapult
        - IPP CommonSensing: Working on the JupyterHub setup with Kubernetes for on-premise deployment
            - Goals:
                - [x] Clear provenance of the setup material
                - [x] Computing environment and storage agnostic: dev laptop (microk8s/minikube), on-premise, or public cloud
                - [x] Simple setup: all Helm/kubectl YAML blueprints in one place on GitHub
                - [x] Optionally offload computing to a distributed Dask cluster, part of the setup
            - Documentation:
                - Setup material available [here](https://github.com/luigidifraia/jupyterhub-platform-tutorials)
                - Deployment instructions [here](https://github.com/luigidifraia/jupyterhub-platform-tutorials/blob/master/datacube/README.md)
            - Blueprints/architecture:
                - Catapult internal environment setup blueprints shared [here](https://github.com/SatelliteApplicationsCatapult/docker-stacks/tree/master/datacube-notebook/configuration/production-environment/storageos)
            - Ongoing:
                - Testing of [DCAL applications](https://github.com/frontiersi/odc-sandbox-notebooks/tree/master/dcal) with Dask
                    - S3 bucket access available from Dask workers, both [public and key based](https://github.com/luigidifraia/docker-stacks/blob/master/datacube-notebook/docs/Deployment.md#aws-s3-access-from-dask-workers)
                    - Cloud masking working, as per [execution example](https://raw.githubusercontent.com/SatelliteApplicationsCatapult/docker-stacks/master/datacube-notebook/configuration/production-environment/storageos/screenshots/06_Dask_Cloud_Masking.png)
                    - Unfortunately median calculation is not yet supported for dask arrays: *AttributeError: module 'dask.array' has no attribute 'nanmedian'*
            - Next steps: End-user validation of the setup
    * GA
        - DE Africa
            - Working with NASA and AMA to acquire initial data for DE Africa, including Landsat and ALOS
            - Developing a Technical Roadmap for internal purposes at first, hopefully can share
        - DE Australia
            - Working on collection upgrade, which will involve freshly indexing
            - Collection upgrade will also involve re-running downstream products (WOfS and FC etc.), which will be a datacube-driven process
            - Work underway to define what an ODC 2.0 [might look like...](https://github.com/opendatacube/datacube-core/wiki/ODC-EP-003---Replace-the-ODC-Index-and-Internal-Database-API)
    * USGS
        - Working with the USGS **Pangeo** Team to stand up a JupyterHub/K8s/EKS implementation in the USGS Secure AWS Space
            - pangeo.chs.usgs.gov
            - https://pangeo.io/architecture.html#where-we-began
            - Richard Signell - https://www.usgs.gov/staff-profiles/richard-p-signell?qt-staff_profile_science_products=0#qt-staff_profile_science_products
            - Scott Henderson - https://github.com/scottyhq/esip-tech-dive/blob/master/notebooks/0-demo-aws.ipynb
                 - geophysicist and python enthusiast University of Washington, @uwescience
            - Ryan Abernathey (Columbia University) - The Future of Data-driven Discovery in the Cloud
        - Planning on attending the ARD19 - **Planet** **Radiant.Earth** Second ARD Workshop on Remote Sensing Data Interoperability - AUGUST 5-7th
            - Labahn, Kline, Renee, Covington, etc to attend also from USGS as well as others from all over the USA
        - Digital Earth Africa
            - We should decide on some target test sites for C2L2 Data - for example: South Africa
            - Developing a conops with Randy Sunne and Ron Dilley at EROS
            - L0Ra and L0Rp - will be no problem - all the way to L2 - still some schedule risk for August - mitigations?
    * AMA
        - Working with GA to get Landsat 5, 7, and 8 data for ARDC countries as well as continental ALOS available as CoG on S3
        - Ongoing notebook development, including SDG & DCAL
        - Working with ESRI to integrate their UI tools with the ODC.  First pass is currently reading ingested data - looking toward a real OGC interface!
        - Testing latest UI/notebook release scheduled for end of month.  Ensuring it gets properly pushed upstream as well
        - Testing UI code & deployments with 1.7
    * FrontierSI
* Other Business
    * ODC Conference 2020
    * Mailing lists
* Next Meeting and Close
    * Date

# Actions
See the [action tracking project](https://github.com/opendatacube/governance/projects/1).
## Outstanding Actions
* ~~[Close out 1.7 Release](https://github.com/opendatacube/datacube-core/projects/1)~~
* ~~[Next ODC Conference structure](https://github.com/opendatacube/governance/projects/1#card-19785173)~~
* [Architecture document](https://github.com/opendatacube/governance/projects/1#card-19785195)
* ~~[Licenses in ODC organisation on GitHub](https://github.com/opendatacube/governance/projects/1#card-19785166)~~
* ~~[PR template text in datacube-core](https://github.com/opendatacube/governance/projects/1#card-19785084)~~
* ~~[Copyright licensing of code contributions](https://github.com/opendatacube/governance/projects/1#card-19785044)~~
* ~~[CSIRO to merge develop branch in to their code](https://github.com/opendatacube/governance/projects/1#card-20415070)~~ -> datacube-core 0.7

# New Actions 
* [Update EP002](https://github.com/opendatacube/governance/projects/1#card-23279065)
* [Update EP001](https://github.com/opendatacube/governance/projects/1#card-23279024)
* [Tidy Enhancement Proposals Wiki](https://github.com/opendatacube/governance/projects/1#card-23278964)
* [Suggestion for Generic setup for k8s repo](https://github.com/opendatacube/governance/projects/1#card-23278932)
* [Draft Code of Conduct](https://github.com/opendatacube/governance/projects/1#card-23278799)
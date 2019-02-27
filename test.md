ODC SC Meeting 20 Agenda/Minutes
2019-02-14
Attendees
Invited
Andrew Cherry (Chair)
Alex Leith (FrontierSI)
David Gavin (GA)
Damien Ayers (GA)
Luigi Di Fraia (Catapult)
Peter Wang (Data61)
Syed Rizvi (AMA)
Randall Sunne (USGS)
Tony Butzer (USGS)
George Dyke (Symbios)
Apologies
Federica Moscato (Catapult)
Matt Paget (CSIRO)
Randall Sunne (USGS)
Damien Ayers (GA)
Attending
Tony
Andrew
Syed
Alex
Dave
George
Peter
Luigi
Kirill
Rob Woodcock joined at 10.50 am
Agenda
Welcome
Previous actions
Copyright issue isn’t a current, it can be closed.
Syed has completed work on the high-level architecture document and this has been incorporated into the ODC docs as well as put on the website. Syed will be discussing this with Rob Woodcock. Docs are available here: https://datacube-core.readthedocs.io/en/latest/architecture/high_level.html 
Long discussion around documentation changes.
Kirill has asked about how to keep documentation up to date with the code, which is especially important when there’s discussion of large changes to code.
An example of work that needs to happen is the refactoring of the prepare scripts and indexing. Consolidation of these scripts should happen in conjunction with improvements to documentation.
Other actions largely complete.
State of the Cube
USGS
Tony has been working in the realm of indexing, as well as with STAC.
Tony has also been working with ODC Lite, building xarrays from metadata on elastic search. These lighter methods could be used as a precursor to using ODC.
DevSeed has a browser application to view COGs on S3.
AMA
Architecture documentation is moving forward.
Ingested NetCDF data is going to move to COGs on S3.
ESRI has been pushing hard to get access to ARDC data.
Brian, Andrew and Syed will be working with Gilberto from GEO and they will be training and informing him on how it works.
S1 ALOS Palsar has been sourced for the five countries in Africa.
Android app is ready, but some further work on the IOS version.
CSIRO
Met with GA a few weeks ago around the IO refactor changes and breakage. Peter is looking at how CSIRO can get their code into the develop branch.
Datacube.save is being worked on by CSIRO
Multi-dimensional index for data and metadata
S3AIO changes to enable parallel write. This requires splitting an array into multiple keys.
Live data monitoring is being worked on, including real-time ingest of files from data sources.
GA
GA are gearing up for Digital Earth Africa. GA would like to get level 2 landsat data for all of Africa soon.
Looking to move on sharing the DEA Sandbox soon.
Catapult
ODC as the core technology for the Common Sensing project.
Looking at getting to a sustainable path for publishing level 2 data. Data provenance is key here. A few methods of ARD preparation are being looked into, and they’re having trouble with classification bands being unreliable.
Also looking at how to architect a UK wide ODC deployment that handles a lot of usage.
FrontierSI
Sandboxes are being utilised this week.
Intention to get more standardised data for the international sandboxes, including Landsat and the two Sentinel products.
Dask work has been working very well, and enables big analyses. This work.
ODC 2020 user conference
Feb-March 2020, Seattle or San Jose?
Types of users
Core developers
Operational infrastructure
Scientists
Decision makers
Content
Partners Forum
Developer streams
Training workshops
External perspective
Syed notes that training needs to be partitioned
First day of introductory training
Second day of focussed technical work, like ops and science
Lots of discussion around the format of the Conference
Concerns raised about mixing in users seeking support with the fast, busy goals of a hackathon or workshop.
The opportunity to bring more people on board the ODC is large, though. And the sharing of success stories is key to building the community and keeping the momentum going.
No clear consensus view on whether it’s a good idea to combine the user forum and the conference.
Enhancement proposals
Look at GeoServer model: https://github.com/geoserver/geoserver/wiki/Proposals 
Start with a simple list, add detail as needed
Examples:
Channels of communication?
Datacube.save?
Consolidation of product/indexing
Dask?
Working groups
Perhaps these should be superceded with enhancement proposal
This conference wrap up
Feedback form - Alex to develop
General feedback on the format is positive. AMA folks feel that the pitches could be a little more structured. But in general, the pitches were a good way to structure the hackathon.
Other business
Next meeting
Thursday the 14th of March
Previous Actions
Copyright issue from Matt and Peter - re USGS August 2017
Still outstanding, no documented resolution, but have a plan and resolution.
In progress with Alex
Architecture documentation and direction from Peter - also architecture sub-committee?
Old google drive doc
Design goals, vocabulary…
In progress with Syed
Core codebase documentation. Large push was made a couple of months ago.
Needs someone to be responsible.
Operational now, work is happening.
Completed
Alex and Andrew to review governance documents and look into way to post minutes of ODC SC meetings publicly.
Pending faster access to website.
Damien to start discussion on GitHub around technical artifacts for a release.
Completed
Alex and George to look at the SC meeting at the conference and including thoughts around working groups.
Completed
Alex to talk to the PF about SC members proposing work, and being given time, say a week as an in-kind support donation from the organisation that they work for.
Completed. PF very supportive of this concept.
New Actions
GA to ensure appropriate text is is on the PR template for the datacube-core repository.
AMA to look at repositories in the ODC Organisation and ensure that licenses are set and that there are no redundant repositories.
George and Alex to talk to the PF around the structure of the 2020 conference, and to clarify on the ‘why’ and ‘what are the outcomes’ of it.
AMA and FrontierSI to look at using the GitHub wiki for minutes and agendas as well as for enhancement proposals.

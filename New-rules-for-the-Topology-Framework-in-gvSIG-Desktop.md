## Table of Contents
* Proposal.
* Brief Description.
* State of the Project Before GSoC.
* Deliverables
* Log of Pull Requests
* Weekly Reports
   * Third Evaluation Period (July 22nd - August 18th) 
       - Week 12 (August 12th - August 18th)
       - Week 11 (August 5th - August 11th)
       - Week 10 (July 29th - August 4th)
       - Week 9 (July 22nd - July 28th)
   * Second Evaluation Period (June 24th - July 21st)
       - Week 8 (July 15th - July 21st)
       - Week 7 (July 8th - July 14th)
       - Week 6 (July 1st - July 7th)
       - Week 5 (June 24th - June 30th)
   * First Evaluation Period (May 27th - June 23rd)
       - Week 4 (June 17th - June 23rd)
       - Week 3 (June 10th - June 16th)
       - Week 2 (June 2nd - June 9th)
       - Week 1 (May 27th - June 2nd)
   * Community Bonding Period (May 6th - May 27th)
   * Pre-Bonding Period (March 25th - April 9th)
* References

## Proposal.

### Brief Description.
 A new topology toolbox. This tool will provide a group of integrity rules that will check the validation of the geometries relationship in the data. A new topology data model can be created for each project. This toolbox provide a new set of tools to navigate, find and fix validation errors different from each topology rule. Right now, there are just a few topology rules implemented with a limited actions. This project will analize, implement and optimize a new set of rules that will be incorporated to this framework. This tools can be created in Java or in Jython through the Scripting composer tool.

### State of the Project Before GSoC.
 Only a few topology rules have been implemented until now, the most of them are still pending to be developed.

### Deliverables.
A new set of topology rules for vector datasets validation/fixing, that will improve and expand the existing one:
* Must be coincident with.
* Must be disjoint.
* Must be covered by endpoint of.
* Points must be covered by line.
* Must be properly inside polygons (PointMustBeProperlyInsidePolygonRule)
* Must be covered by boundary of.
* Must not overlap (Must not overlap polygon).
* Must not have gaps.
* Contains point.
* Contains one point.
* Must not overlap with.
* Must be covered by.

Each implemented function will include relevant documentation and tests.

### Log of Pull Requests
Pull Request - Description - Date - Status

### Weekly Reports.

Third Evaluation Period (July 22nd - August 18th)

* Week 12 (August 12th - August 18th)

* Week 11 (August 5th - August 11th)
  - Topological rule: Must be covered by.
* Week 10 (July 29th - August 4th)
  - Topological rule: Must not overlap with.
* Week 9 (July 22nd - July 28th)
  - Topological rule: Contains point.
  - Topological rule: Contains one point.
Second Evaluation Period (June 24th - July 21st)

* Week 8 (July 15th - July 21st)
  - Topological rule: - Must not have gaps.
* Week 7 (July 8th - July 14th)
  - Topological rule: - Must not overlap (Must not overlap polygon).
* Week 6 (July 1st - July 7th)
  - Topological rule: Must be covered by boundary of.
* Week 5 (June 24th - June 30th)
  - Topological rule: Must be properly inside polygons (PointMustBeProperlyInsidePolygonRule)

First Evaluation Period (May 27th - June 23rd)

* Week 4 (June 17th - June 23rd)
  - Topological rule: Must be covered by endpoint of.
  - Topological rule: Points must be covered by line.
* Week 3 (June 10th - June 16th)
  - Topological rule: Must be disjoint.
* Week 2 (June 2nd - June 9th)
  - Topological rule: Must be coincident with.
* Week 1 (May 27th - June 2nd)
  - Topological rule: Must be coincident with.

Community Bonding Period (May 6, 2019 - May 27, 2019)
* Familiarize more deeply with the code, with the mentors of the project and with the documentation.
* Study the Topology Framework API.
* Study the algorithm for a correct implementation according to the established rules.
* Set up the development environment.
* Interact with mentors, introduce myself to the community and actively get involved in the discussion.
* Set up the wiki page to keep track of weekly progress.
* Introduce myself and the project on OSGeo's SOC mailing list.
* Improve in the creation of scripts

Pre-Bonding Period  
* Set up working environment, choose tools to be used in the project and set up repository.
* Familiarize more deeply with the community.
* Review and learn as much as possible about Python, Jython and Java.
* Test the topology plugin and study the code of some rules that are already made.

## References.
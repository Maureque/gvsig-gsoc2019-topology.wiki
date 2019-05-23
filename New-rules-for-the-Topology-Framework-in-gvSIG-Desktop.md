# New rules for the Topology Framework in gvSIG Desktop - GSoC 2019

## Table of Contents
* Idea [create new rules for the Topology Framework in gvSIG Desktop](https://wiki.osgeo.org/wiki/GvSIG_GSoC_2019_Ideas)
* Proposal
* Mentors
* Brief Description of the idea
* State of the Project Before GSoC
* Addition that the project will bring to the software
* Future Developments
* Timeline
* Getting Started
* Pre-requisites
* Installing
* Running
* Checking
* Author
* License
* Acknowledgments
* References
* Annexed
* Test to validate skills

## Proposal.
### Mentors.
 Óscar Martínez, Mario Carrera, Alfred de Jager, Francisco Peñarrubia.
### Brief Description of the idea.
 A new topology toolbox. This tool will provide a group of integrity rules that will check the validation of the geometries relationship in the data. A new topology data model can be created for each project. This toolbox provide a new set of tools to navigate, find and fix validation errors different from each topology rule. Right now, there are just a few topology rules implemented with a limited actions. This project will analize, implement and optimize a new set of rules that will be incorporated to this framework. This tools can be created in Java or in Jython through the Scripting composer tool.

### State of the Project Before GSoC.
 Only a few topology rules have been implemented until now, the most of them are still pending to be developed.

### Addition that the project will bring to the software.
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

### Future developments. 
First of all, after GSoC i’ll keep in touch and contributing with the project. On the other hand, the source code will be shared on public repositories and will be integrated in the gvSIG project workflow, with the aim that anyone could contribute too.

### Timeline.
April 09, 2019 – May 06, 2019 (Before the official coding time). 
* Set up working environment, choose tools to be used in the project and set up repository.
* Familiarize more deeply with the community.
* Review and learn as much as possible about Python, Jython and Java.
* Test the topology plugin and study the code of some rules that are already         made.

May 6, 2019 - May 27, 2019  (Community Bonding Period).
* Familiarize more deeply with the code, with the mentors of the project and with the documentation.
* Study the Topology Framework API.
* Study the algorithm for a correct implementation according to the established rules.

May 27, 2019 - June 24, 2019 (Coding period starts). 
May 27- June 02
* Define all the required, all the corresponding Classes and Objects.
* Define the interactions with the database.
* Weekly reports.

June 03 - June 09
* Test and debug the developed code. 
* Weekly reports.

June 10 - June 16
* Test and debug the developed code. 
* Test and document existing code more thoroughly.
* Weekly reports.

June 17 - June 23
* Test and document existing code more thoroughly.
* Weekly reports.

June 24, 2019 (beginning)- June 28, 2019 (deadline). 
* Submit evaluations.

June 28, 2019 – July 22, 2019.
June 28 - July 07
* Optimize algorithms.
* Weekly reports.

July 08- July 14
* Optimize algorithms.
* Test and debug the developed code.
* Test and document existing code more thoroughly.
* Weekly reports.

July 15- July 22
* Test and debug the developed code.
* Test and document existing code more thoroughly.
* Weekly reports.

July 22, 2019 (beginning)- July 26, 2019 (deadline).
* Submit evaluations.

July 26, 2019 - August 19, 2019.
July 26 - July 28
* Test, debug and improve the developed code.
* Weekly reports.

July 29 - August 04
* Test, debug and improve the developed code.
* Generate documentation specially oriented to users without any programming  knowledge. 
* Weekly reports.

August 05 - August 11
* Make further changes in the code to improve the functionality.
* Improve existing documentation.
* Weekly reports.

August 12 - August 18
* Make further changes in the code to improve the functionality.
* Improve existing documentation.
* Weekly reports.

August 19, 2019 - August 26, 2019.
* Submit the developed code and documentation.
* Submit final evaluations.

After August 26, 2019.
* Keep in touch with the gvSIG community and keep working on the project.

### Getting started.

Some comments and resources are included in order to help with gvSIG's downloading/launching process and test's downloading/running process.

### Pre-requisites.

* JRE/OpenJRE 7 or later
* [gvSIG 2.4.0](http://www.gvsig.com/en/products/gvsig-desktop/downloads) - Download

Download and install the appropriate **JRE/OpenJRE** version for the corresponding **OS** and **architecture**.  
Download the appropriate version of **gvSIG Portable** for the corresponding **OS** and **architecture**.  
Uncompress the ZIP file, **NOT** directly in ```C:\``` (Windows) or ```/dev/sda/``` (Linux) and in a path with **NO** spaces.  
E.g., create a ```gvsig-desktop``` folder in ```C:\``` (Windows) or ```/dev/sda/``` (Linux) and uncompress there.  
Inside gvSIG's decompressed folder, search for ```gvsig-desktop.cmd``` (Windows) or ```gvSIG.sh``` (Linux) and execute it.

### Installing.

* [Add-ons manager](https://www.youtube.com/watch?v=PrGhD9qm8ok) - Tutorial Video
* [Install add-on from file](https://www.youtube.com/watch?v=2kcNanjW5Y8) - Tutorial Video

Install it through gvSIG's add-ons manager.  
Re-start gvSIG.

### Running.

* [Scripting launcher/composer](https://www.youtube.com/watch?v=ea5ZjpIEHaE) - Tutorial Video

### Checking.

* [gvSIG course](https://www.youtube.com/playlist?list=PLTwZbMzUIxFINjiceQ4yTauymW9d0jYVh) - Tutorial Videos

## Author.

* Mauro Carlevaro

## License.

This project is licensed under the GPLv3 License. See the [LICENSE](LICENSE) file for details.

## Acknowledgments.

* [gvSIG Association](http://www.gvsig.com/es)
* [OSGeo](https://www.osgeo.org/)

## References.


## Annexed.
## Test to validate skills.
Test summary: Having two layer in a View, one point layer and one polygon layer. Create a script in Jython that will find if a point is inside a polygon and show a list of them. Create a new layer just with the points that are inside a polygon, and if a polygon doesn't have any point, create one in its centroid.
Test published in: https://github.com/Maureque/GSoC_2019
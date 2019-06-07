## Table of Contents
* [Proposal](#proposal)
* [Brief Description](#brief-description)
* [State of the Project Before GSoC](#state-of-the-project-before-gsoc)
* [The addition that the project bring to the software](#The-addition-that-the-project-bring-to-the-software)
* [Deliverables](#deliverables)
* [Timeline](#timeline)
   * [Pre-Bonding Period (March 25th - April 9th)](#pre-bonding-period-march-25th---april-9th)
   * [Community Bonding Period (May 6th - May 27th)](#community-bonding-period-may-6th---may-27th)
   * [First Evaluation Period (May 27th - June 23rd)](#first-evaluation-period-may-27th---june-23rd)
      * [Week 1 (May 27th - June 2nd)](#week-1-may-27th---june-2nd)
      * [Week 2 (June 3rd - June 9th)](#week-2-june-3rd---june-9th)
      * [Week 3 (June 10th - June 16th)](#week-3-june-10th---june-16th)
      * [Week 4 (June 17th - June 23rd)](#week-4-june-17th---june-23rd)
   * [Second Evaluation Period (June 24th - July 21st)](#second-evaluation-period-june-24th---july-21st)
      * [Week 5 (June 24th - June 30th)](#week-5-june-24th---june-30th)
      * [Week 6 (July 1st - July 7th)](#week-6-july-1st---july-7th)
      * [Week 7 (July 8th - July 14th)](#week-7-july-8th---july-14th)
      * [Week 8 (July 15th - July 21st)](#week-8-july-15th---july-21st)
   * [Third Evaluation Period (July 22nd - August 18th)](#third-evaluation-period-july-22nd---august-18th)
      * [Week 9 (July 22nd - July 28th)](#week-9-july-22nd---july-28th)
      * [Week 10 (July 29th - August 4th)](#week-10-july-29th---august-4th)
      * [Week 11 (August 5th - August 11th)](#week-11-august-5th---august-11th)
      * [Week 12 (August 12th - August 18th)](#week-12-august-12th---august-18th)  
* [Log of Pull Requests](#log-of-pull-requests)
* [Weekly Reports](#weekly-reports)
* [References](#references)
* [Student Information](#student-information)
   - [Computing experience](#computing-experience)
   - [GIS experience as a user](#gis-experience-as-a-user)
   - [GIS programming](#gis-programming)


## Proposal.
* Project Title: *New rules for the Topology Framework in gvSIG Desktop*.
* Student: Mauro Carlevaro.
* Mentors: Óscar Martínez, Mario Carrera Rodriguez, Alfred de Jager and Francisco Peñarrubia.
* Repository: [Link to GitHub repository](https://github.com/Maureque/gvsig-gsoc2019-topology)

### Brief Description.
 A new topology toolbox. This tool will provide a group of integrity rules that will check the validation of the geometries relationship in the data. A new topology data model can be created for each project. This toolbox provide a new set of tools to navigate, find and fix validation errors different from each topology rule. Right now, there are just a few topology rules implemented with a limited actions. This project will analize, implement and optimize a new set of rules that will be incorporated to this framework. This tools can be created in Java or in Jython through the Scripting composer tool.

### State of the Project Before GSoC.
 Only a few topology rules have been implemented until now, the most of them are still pending to be developed.

### The addition that the project bring to the software.
A new set of topology rules for vector datasets validation and fixing is implemented, which improve and expand the existing before.

## Deliverables.
A new set of topology rules for vector datasets validation/fixing, that will improve and expand the existing one:
* [**Must be coincident with.**](https://github.com/Maureque/gvsig-gsoc2019-topology/wiki/Must-be-coincident-with)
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

## Timeline.
### *Pre Coding Period*.
* ### Pre-Bonding Period (March 25th - April 9th)
  - Set up working environment, choose tools to be used in the project and set up repository.
  - Familiarize more deeply with the community.
  - Review and learn as much as possible about Python, Jython and Java.
  - Test the topology plugin and study the code of some rules that are already made.

* ### Community Bonding Period (May 6th - May 27th)
  - Familiarize more deeply with the code, with the mentors of the project and with the documentation.
  - Study the Topology Framework API.
  - Study the algorithm for a correct implementation according to the established rules.
  - Set up the development environment.
  - Interact with mentors, introduce myself to the community and actively get involved in the discussion.
  - Set up the wiki page to keep track of weekly progress.
  - Introduce myself and the project on OSGeo's SOC mailing list.
  - Improve in the creation of scripts
### *Coding Period*.
* ### First Evaluation Period (May 27th - June 23rd)
#### Week 1 (May 27th - June 2nd)
- [x] Define all the required, all the corresponding Classes and Objects.
- [x] Define the interactions.
- [x] **Topological rule:** [**Must be coincident with.**](https://github.com/Maureque/gvsig-gsoc2019-topology/wiki/Must-be-coincident-with)
- [x]  [Weekly report.](https://github.com/Maureque/gvsig-gsoc2019-topology/wiki/Report-Week-1-(May-27th-to-June-2nd) )

#### Week 2 (June 3rd - June 9th)
- [ ] **Topological rule:** [**Must be coincident with. Integrate topological rule with the topology framework.**](https://github.com/Maureque/TopologyRuleMustBeCoincidentWithPoint)
- [ ] Test and debug the developed code. 
- [x] [Weekly report.](https://github.com/Maureque/gvsig-gsoc2019-topology/wiki/Report-Week-2-(June-3rd-to-June-9th) )
#### Week 3 (June 10th - June 16th)
      - Topological rule: Must be covered by endpoint of.
      - Test and debug the developed code. 
      - Test and document existing code more thoroughly.
      - Weekly report.   
#### Week 4 (June 17th - June 23rd)
      - Topological rule: Must be covered by endpoint of.
      - Topological rule: Points must be covered by line.
      - Test and document existing code more thoroughly.
      - Weekly report.
    
#### June 24th (beginning)- June 28th (deadline).
      - Submit Evaluations.

* ### Second Evaluation Period (June 24th - July 21st).
#### Week 5 (June 24th - June 30th)
      - Topological rule: Must be properly inside polygons.
      - Weekly report.
#### Week 6 (July 1st - July 7th)
      - Topological rule: Must be covered by boundary of.
      - Optimize algorithms.
      - Weekly report.(PointMustBeProperlyInsidePolygonRule)
#### Week 7 (July 8th - July 14th)
      - Topological rule: - Must not overlap (Must not overlap polygon).
      - Optimize algorithms.
      - Test and debug the developed code.
      - Test and document existing code more thoroughly.
      - Weekly report.
#### Week 8 (July 15th - July 21st)
      - Topological rule: - Must not have gaps.
      - Test and debug the developed code.
      - Test and document existing code more thoroughly.
      - Weekly report.

#### July 22nd (beginning)- July 26th (deadline).
      - Submit Evaluations.

* ### Third Evaluation Period (July 22nd - August 18th)
#### Week 9 (July 22nd - July 28th)
      - Topological rule: Contains point.
      - Topological rule: Contains one point.
      - Test, debug and improve the developed code.
      - Weekly report.
#### Week 10 (July 29th - August 4th)
      
      - Topological rule: Must not overlap with.    
      - Test, debug and improve the developed code.
      - Generate documentation specially oriented to users without any programming knowledge.    
      - Weekly report.

#### Week 11 (August 5th - August 11th)
      - Topological rule: Must be covered by.
      - Make further changes in the code to improve the functionality.
      - Improve existing documentation.
      - Weekly report.    
####  Week 12 (August 12th - August 18th)  
      - Make further changes in the code to improve the functionality.
      - Improve existing documentation.
      - Weekly report.
####  August 19th (beginning)- August 26th (deadline).
      - Submit Final work product and evaluations.

## Log of Pull Requests
| Pull Request  |  Description | Date  | Status  |
|---|---|---|---|

## Weekly Reports.
Section for listing the links to the weekly reports.
    
* [Community Bondig Period (May 6th – May 27th).](https://github.com/Maureque/gvsig-gsoc2019-topology/wiki/Community-Bonding-Period)
* [Report Week 1 (May 27th to June 2nd).](https://github.com/Maureque/gvsig-gsoc2019-topology/wiki/Report-Week-1-(May-27th-to-June-2nd) )

## References.
* Colombana, Carlos. *5th gvSIG Uruguay Conference. Material of the lecture and workshop - Scripting: Exprimiendo / Extendiendo gvSIG*, 2018. [online]. Available: [Scripting: Exprimiendo / Extendiendo gvSIG.](http://www.gvsig.com/es/eventos/jornadas-uruguay/2018/comunicaciones/-/asset_publisher/zAf8UO2Aurwr/content/taller-2-scripting-exprimiendo-extendiendo-gvsig?)
* Google Summer of Code. *Resources*. [online]. Available: https://developers.google.com/open-source/gsoc/videos#ive_been_accepted_what_now
* gvSIG Association. *Documentación de Scripting en gvSIG 2.4*. [online]. Available: [Documentación de Scripting en gvSIG 2.4.](http://downloads.gvsig.org/download/web/es/build/html/scripting_devel_guide/2.4/index.html)
* gvSIG Association. Carrera, Mario. *gvsig desktop scripting GeometriesTo2D*. [online]. Available: [Geometries to 2D.](https://github.com/gvSIGAssociation/gvsig-desktop-scripting-GeometriesTo2D/blob/1a72ccb9ac00fb749217608bf29fdc26503cdc0c/geometriesTo2D.py)
* gvSIG Association. Martínez, Oscar. *gvsig desktop scripting SetZFromRaster*. [online]. Available: [Set Z from raster.](https://github.com/gvSIGAssociation/gvsig-desktop-scripting-SetZFromRaster/blob/f7f4af4803e4c8cf0ded65f771f97a759314e12f/setZFromRaster.py)
* gvSIG Association. Martínez, Oscar. *Introducción al Módulo de Scripting en gvSIG 2.1.* [online]. Available: [Introducción al Módulo de Scripting en gvSIG 2.1](http://www.gvsig.com/es/divulgacion/ponencias/-/asset_publisher/1TjDtHDHksUT/content/introduction-to-the-scripting-module-in-gvsig-2-1?_101_INSTANCE_1TjDtHDHksUT_redirect=http%3A%2F%2Fwww.gvsig.com%2Fes%2Fdivulgacion%2Fponencias%3Fp_p_id%3D101_INSTANCE_1TjDtHDHksUT%26p_p_lifecycle%3D0%26p_p_state%3Dnormal%26p_p_mode%3Dview%26p_p_col_id%3Dcolumn-1%26p_p_col_count%3D1%26p_r_p_564233524_categoryId%3D25969%26p_r_p_564233524_resetCur%3Dtrue&redirect=http%3A%2F%2Fwww.gvsig.com%2Fes%2Fdivulgacion%2Fponencias%3Fp_p_id%3D101_INSTANCE_1TjDtHDHksUT%26p_p_lifecycle%3D0%26p_p_state%3Dnormal%26p_p_mode%3Dview%26p_p_col_id%3Dcolumn-1%26p_p_col_count%3D1%26p_r_p_564233524_categoryId%3D25969%26p_r_p_564233524_resetCur%3Dtrue)
* gvSIG Association. Martínez, Oscar. *Topology Rules for gvSIG Desktop: Development guide.* [online]. Available: [Development Guide.](https://docs.google.com/document/d/1th0CVKOr918ltBI9czTJsRKAYSGnY6xpiY1R2415QMU)
* gvSIG blog. *Camino a gvSIG 2.5: Topología*, 2019. [online]. Available: [Camino a gvSIG 2.5: Topología.](https://blog.gvsig.org/2019/02/12/camino-a-gvsig-2-5-topologia)

* gvsig projects. [online]. Available: [gvSIG Projects - Topological rules.](http://devel.gvsig.org/svn/gvsig-projects-pool/org.gvsig.topology/trunk/org.gvsig.topology/org.gvsig.topology.lib/org.gvsig.topology.lib.impl/src/main/java/org/gvsig/topology/rule)

* Jambrina Gabriel, Solla Viviana. Estudio de algoritmos de localización de Reflectores de Rutas en un Sistema Autónomo de Internet. Facultad de Ingeniería, Universidad de la República, 2016. [online]. Available: https://www.colibri.udelar.edu.uy/jspui/bitstream/20.500.12008/19029/1/2524.pdf

* Kovalevsky, Vladimir. Algorithms and Data Structures for Computer Topology. Institute of Computer Graphics, University of Rostock. [online]. Available: http://www.kovalevsky.de/TopAlgShort3.pdf

## Student Information

* Country: Uruguay

* School and Degree.
    * Technological University (UTEC, Fray Bentos, Uruguay), Student of Bachelor of IT (2019-2022).
    * University of Engineering (ORT, Montevideo, Uruguay), Programmer Analyst (2014-2018).
    * University of Engineering (UdelaR, Montevideo, Uruguay), Cartographic Technician (2013-2016).

* #### Computing experience:
I have been working as a web developer and implementing geographic information systems. The technologies that i work with daily are: Java, Python, MySQL, PostgreSQL/PostGIS, Apache Tomcat and GeoServer.

* #### GIS experience as a user: 
I have experience using gvSIG and QGIS. Thematic cartography course (Uruguay edition), dictated by The National Geographic Institute and the National Geographic Information Center of Spain. 40 hours duration.
Participation in the webinar *gvSIG applied to wildlife and protected natural spaces*, on October 14, 2014, made by MundoGEO and Asociación gvSIG, with 60 minutes duration. 

* #### GIS programming:
    * Colombana, Carlos. *5th gvSIG Uruguay Conference. Material of the lecture and workshop - Scripting: Exprimiendo / Extendiendo gvSIG*, 2018. [online]. Available: http://www.gvsig.com/es/eventos/jornadas-uruguay/2018/comunicaciones/-/asset_publisher/zAf8UO2Aurwr/content/taller-2-scripting-exprimiendo-extendiendo-gvsig?
    * gvSIG Association. *MOOC course - Introduction to Scripting in gvSIG 2.1*, 2014. [online]. Available: https://blog.gvsig.org/2014/10/30/curso-introduccion-a-scripting-en-gvsig-2-1-en-espanol-gratuito/

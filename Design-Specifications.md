wireframe diagram of web site : what are the pages, and what will they show, how are they connected?


**Database Structure** (Source: http://heuristnetwork.org/define-database-structure/)

Record Types - These define the type of entities or research objects you wish to capture (e.g. Person).
Person (One record for each Team Member)

Fields - These are the properties or attributes that describe your record types (e.g. Gender, Age, Height etc.).
Name (First and Last)
IT background of each member (Education, Work, Activities/Projects)

Team Member's Name
Image of Each Cohort Member
IT Background (Education, Work, Activities/Projects)

One Record 



**Design Considerations** Written by: (Source: https://en.wikipedia.org/wiki/Software_design)
* Compatibility – It must work on the chrome browser at a bare minimum.
* Extensibility – This works closely with modularity since we are a modular design approach.
* Modularity – It will be developed where additional work packages may be added and integrated regularly with testing each package being able to be integrated seamlessly.
* Fault-Tolerance – AWS will be our choice of host so any risk for critical faults are transferred to our host and we will be versioning control.
* Maintainability – We are using a simple design approach, so any delivery items are going to be simple and not overly complex and will be designing as we are debugging, following a checklist/ standard.
* Reliability – The website is a simple design and low function and our host will ensure website reliability.Reusability – this is literally the same thing as modularity.
* Robustness – This is nil because the website will be of a simple design following a modular design approach. It will also be tested against practices checklists.
* Security – Our website will be developed with best practices in mind, testing using software programs / suites such as samurai WTF and other FOSS tools. We will also be actively testing against best practices and implementing access controls.
* Usability – This is a simple website design so usability should not be too big of a concern, the only usability thing that may challenge this will be integrating our Access controls. as we are designing a simple portfolio website the amount of a learning curve is next to nil as it is just a dynamic webpage.
* Performance – The website should operate fine and the responsiveness will be addressed as we will be following website / coding standards addressing this.
* Portability – We are designing the website to adhere to responsive design specifications and expand to other browsers.
* Scalability – This is almost entirely dependent on our Host.
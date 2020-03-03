
**Wireframe diagram of the group portfolio website (Written by Zhenya Weston)**

Website Pages: Home Page, three individual portfolios, F,A,Q, User Panel, About and Contact Us page.

Pages will be connected via navigation links. The user panel will be only accessed after logging in with a user account and will be able to edit individual portfolios based on user privileges.

What will each page show:
* **Home page** will show nav links, brief team member bios with links to the individual portfolios to get more info. There will be a Search bar, Login bar. Each Team Member Bio will have an Image.
* **Individual Portfolios** will have a similar layout to the Home Page but with a lot more detailed info about each team member
* **F.A.Q** will have just some Questions and answer about our team and the website
* **User Panel** will have the ability to manage user settings, upload files, etc.
* **About and Contact Us** page will have information about our team as well a submission form to contact our team (This possibly will split into two separate pages)

Link to wire diagram is below:
https://imgur.com/ffdjNJJ 
***************************

**Database Structure (Written by: Bernardo Pepa)** 

Updated 3/2/20:
Database structure is still the same; however, the primary programming language is Javascript and it's being hosted on Webflow's own databases. 

Programming Language: PHP
Database: MySQL

Record Types - These define the type of entities or research objects you wish to capture (e.g. Web Page, Person, Organization, Digital Media, etc.).

* Primary Record Type: Person
* Note: Each team member will have their own record in the database. 

Fields - These are the properties or attributes that describe your record types (e.g. Gender, Age, Height etc.).

Primary Fields:
* Team Member's Name (First and Last)
* Image of Each Cohort Member
* IT Background 
   * Education
   * Work
   * Activities/Projects

Field Types: text, whole numbers, decimal numbers, dates

Table Structure Sample

![](https://i.imgur.com/Ln8HbdM.png)

Sources: http://heuristnetwork.org/define-database-structure/ | https://www.advanced-ict.info/databases/structure.html

*********************************

**Use of External Files (Written by: Bernardo Pepa)**

Updated 3/2/20: 
All data will now be stored in Webflow's own databases. 

All data will be stored in the database on the web server (AWS - Amazon Web Services).
Additional storage sites are not expected to be used at this time. 

*********************************

**Design Considerations (Written by: Kim Tewksbury)**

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

Source: https://en.wikipedia.org/wiki/Software_design

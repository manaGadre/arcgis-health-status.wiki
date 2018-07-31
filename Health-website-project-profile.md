#  1.	The goal of the project

Health website aims to present an overall view of the health of all product websites and accelerate the process of identifying the status of the product website and its internal content. It will assist the project manager to track the working of product websites in one place. The website will be accessible to Esri internal users. The content on the health website will be updated manually. All the features mentioned in the metrics will be processed automatically. Apart from initial development and issues (if any) website will be fully automated. The overall duration of the project for the first release from planning to implementation will be 8 weeks.

## 1.1.	Main issues

Doc Framework Team is in-charge to administer, release and maintain more than ten product websites. If the product website is down or the webpage taking more time to load, if some function is misbehaving, there should be an automated system to send alerts to the team. Internal users log issues if they come across these problems, it will be helpful if there is a way to check whether the issue is encountered by the team. 

## 1.2.	 Key ideas

The team is building a multipage website which will show the status of every product website in the form of flags. These status flags will show the status of the product website on all the different servers. Ex. Dev, Stag etc. 
It will contain escalation matrix which will notify the responsible developer or other team members if function cross threshold value. Ex. Page load takes more than 10 seconds. As mentioned in the goal, these functions will be fully automated.

***

# 2.	Features
| Feature description | Metric | Notes |
| --------------------| ------ | ----- |
| Show status of every product website in the form of flags. These status flags will show the status of the product website on all the different servers. The following list of product websites will be displayed on health website: | All the URLs are expected to be running. The status flags will be: | 1. Normal – Website is up running properly |
| [storymaps.arcgis.com](http://storymaps.arcgis.com/) | | 2. Warning – Problem Severity 2, the action is required.| 
| [desktop.arcgis.com](http://desktop.arcgis.com/) | | 3. Service disruption – Problem Severity 1, the website is down and not functioning. |
| [doc.arcgis.com](http://doc.arcgis.com/) | | 4. Informational message – Changes committed and deployed on the website.|
| [doc.resources.com](http://docresources/) | | |
| [learn.arcgis.com](http://learn.arcgis.com/) | | |
| [livingatlas.arcgis.com](https://livingatlas.arcgis.com/) | | |
| [pro.arcgis.com](http://pro.arcgis.com/en/pro-app/) | | |
| [resources.arcgis.com](http://resources.arcgis.com/) | | |
| [server.arcgis.com](http://server.arcgis.com/) | | |
| [solutions.arcgis.com](http://solutions.arcgis.com/) | | |
| Track the performance of the product websites based on the page load time. | The threshold value of the expected time. |
| Auto-notification to an alias. In case of dysfunction send alerts to the team members informing the status of the website. |	
|The notice board. It will display the latest updates. Error messages, status change, performance status change.| | | 	
|Input from blogs to notice board. It will provide updates on the website. Ex: If Doc Framework team received an issue. it's showing a warning on status. now using this input, the team can send an update to notice board that work is in progress.| Particular tags will redirect the post to the notice board of the health website.| |	

***
 
#  3.	Module-wise description

## 3.1.	Web-based GUI Responsibilities:

1. Uniform look and feel between all the web pages
2. Follow Esri’s standard website structure (Calcite)
3. Compatibility to any browser to provide ease for the user
4. Shall be implemented using HTML5/CSS3 and JavaScript

## 3.2.	Backend Management Responsibilities:

1. The logic to identify the status of the website
2. Send alerts on the escalation metrics to the responsible team member 
3. Identify functions crossing threshold values
4. Search Facility for easy navigation

***


# 4.	Health website audience / user / visitors:
* Doc Framework Team
* Content creators (Authors)

|        | Team and members details | Contact details | Description of role and responsibility |
|------- | -------------------------| --------------- | -------------------------------------- |	
| Team | Doc Framework Team | Doc_Admin@esri.com | Doc Framework team design, build and maintain product websites. This includes Learn ArcGIS. The team administrates and release updates made to these websites. |	
| Project Manager | Eleanor Haier | EHaire@esri.com | As the lead for the doc framework team, the Project Manager needs to be able to confirm at any time that the sites that the team manages, are operating successfully. When they are not, the manager needs to be alerted to the situation quickly. This enables the manager to proactively tell stakeholders that the team is aware of a problem and trying to resolve it. | 
| Developer | Sanjib Panda | SPanda@esri.com | Developers are responsible to design, develop and maintain the websites. Developers take care of the deployment and release of the product websites. Integrate the new features and assist other teams collaborating on product websites. |	
|  | Bradley Wertman | BWertman@esri.com |
|  | Amie Broadbent | ABroadbent@esri.com |
|  | Janani Janardhan | JJanardhanan@esri.com |
| Product Engineer | Manali Gadre | MGadre@esri.com | Product Engineer involved in the planning and design phase of the project and works closely with developers and the manager. Product Engineer is responsible to run the project work smoothly. Product engineer manage issues logged on GitHub. Some issues may not be well defined or don’t necessarily need a fix. These issues are solved where other issues are labeled and assigned to the responsible person on the team. |


#  5.	Programming-design languages/ Interfaces/Tools/ Frameworks/Servers planning to use
**Design languages:** HTML5, CSS3, JavaScript, jQuery

**Programming Language:** Python, Ruby

**Tools:** Git, GitHub

**Framework:** Calcite

**Host Servers:** Core (Developer), Crux(Staging), Kernel and Nucleus (Production)

# 6. Future Enhancement
| Feature description | Metric |
| --------------------| ------ |
| When a web page is modified, the date and time of modification should be displayed. |Meta data. The date of the file, Timestamp and the date embedded in the file will be used.| 
| Dysfunction and rendering of the page |Display publication and version number. Functional test and loading the page.| 
| Display owner / responsible person's name next to every specific website/ product | |
| SEO error reporting | plugin to online tool | 
| Verify daily database backup | CMS DB folder | 
| Deployment history | Tools like Jenkin has the deployment history and last push. When CMS pages are published, the recorded log can be used for deployment. | 
| Line check | Publication GUID | 
| Check whether the search engine is working. | Run example queries in the search engine. | 
| All in one monitoring solution: Website monitoring, Server monitoring, Cloud monitoring, Application performance, Real user monitoring| |




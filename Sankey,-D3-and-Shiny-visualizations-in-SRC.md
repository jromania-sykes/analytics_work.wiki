##Summary

I met with Diane and Danillo on the topic of integrating the Sankey site into SRC. My take aways from that discussion are as follows.

* Danilo would probably not be the person to 'create' visualization artifacts.  Danilo is a key contributor on several projects and Diane would probably look to another report writer to do that type of work.  
* Shiny visualizations require knowledge of R language.  
* D3 visualizations require a knowledge of javascript, HTML5 and D3 library.
* SRC is an ASP.net site that uses SRSS that can be modified to serve up D3 and Shiny documents.  
* John R. can do the integration if makes sense from a resource perspective.

## Features and artifacts
Requirements of feature set will impact time to production.

* Visualize and explore live data.  This requires database connection to data and either SRC would manage the MVC for interaction or the current Sankey site.
* Fine grained control who can see data.  This requires more than a page of links.  A 'visualization' would need to be added as a new type of SRC report.
* Add a fully self-contained static html page
* Add an interactive, but not real-time time page
* Ability to determine information about who created, added graph and when.

## Development/Integration 
Some development scenarios are listed below from simple to challenging and more time-consuming.

* We add a link or button to SRC to forward user to the new site effective using SRC as a secure gateway to Data visualization site. This would uses SRC as a proxy.  No page on Data Visualization site is viewable without proxy.

* We add a page of links to SRC to forward user to pages that are loaded onto SRC file system.  All pages are fully rendered. No live realtime data.  We would need to design a method to manage these links/reports.

* We add visualizations as a new type of report in SRC.  We get finer grained control over who can see reports.  We need to maintain user lists.

* Another possibility is we continue to develop the new visualization Dashboard outside SRC.


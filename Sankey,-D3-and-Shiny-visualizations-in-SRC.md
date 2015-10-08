##Summary

I met with Diane and Danilo on the topic of integrating the Sankey site into the SRC platform. My take aways from that discussion and some general points follows.

* Danilo would probably not be the person to 'create' visualization artifacts.  Danilo is a key contributor on several projects and Diane would probably look to another report writer to do that type of work.  
* Shiny visualizations require knowledge of 'R' language.  
* D3 visualizations require a knowledge of javascript, HTML5 and D3 library.
* SRC is an ASP.net site that uses SRSS that can be modified to serve up D3 and Shiny documents.  
* John R. can do the integration if makes sense from a resource perspective.

## Features and artifacts
Below is a list of key features whose inclusion set will impact the approach and development time.

* Visualize and explore live data.  This requires a database connection and either SRC or or the current Sankey ASP.net site would need manage the MVC to service the user interaction.
* Fine-grained control of who can see data.  This would require that a 'visualization' be added as a new type of SRC report in the SRC code base.  Ability to determine information about who created, added graph and when.
* Visualizations can only be a fully self-contained static html page.  This would eliminate the Sankey site.  We can probably do a lot here by pulling data into page and picking some obvious report parameters.   (IE,.. 24 hours Nikon)
* Add an interactive, but not real-time time page.  This puts a json representing of data onto the SRC filesystem.  Filters are applied on local data.

## Development/Integration 
Some development scenarios are listed below from simple to challenging and more time-consuming.

* We add a link or button to SRC to forward user to the new site effective using SRC as a secure gateway to Data visualization site. This would uses SRC as a proxy.  No page on Data Visualization site is viewable without proxy.

* We add a page of links to SRC to forward user to pages that are loaded onto SRC file system.  All pages are fully rendered. No live real-time data.  We would need to design a method to manage these links/reports.

* We add visualizations as a new type of report in SRC.  We get fine-grained control over who can see reports.  We need to maintain user lists.

* Another possibility is we continue to develop the new visualization Dashboard outside SRC an improve the security strategy.


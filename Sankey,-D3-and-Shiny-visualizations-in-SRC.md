##Summary

I met with Diane and Danillo on the topic of integrating the Sankey site into SRC. My take aways from that discussion are as follows.

* Danilo would probably not be the person to 'create' visualization artifacts.  Danilo is a key contributor on several projects. Diane would probably look to another report writer to do that type of work.   
* SRC is an ASP.net site that uses SRSS that can be modified to serve up D3 and Shiny documents.  There are various approaches of varying difficulty presented below.

## Features and artifacts
* Visualize and explore live data.  This requires database connection to data. 
* Fine grained control who can see data.  This requires more than a page of links.  A 'visualization' would need to be added as a new type of report.
* Add a fully self contained static html page
* Add an interactive by not real time page
* Ability to determine information about who created, added graph and when

## Development/Integration 
Listed from simple to challenging to time consuming

*We add a link or button to SRC to forward user to new site.  This uses SRC as a proxy.  No page on Data Visualization site is viewable without proxy.

*We add a page of links to SRC to forward user to pages that are loaded onto SRC file system.  All pages are fully rendered. No live realtime data.

*We add visualizations as a new type of report in SRC.  We get finer grained control over who can see reports.  We need to maintain user lists.




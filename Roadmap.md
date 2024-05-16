***Status: Sporadically in development***

This is a list of all upcoming updates and issues to be resolved. I will not be using the issues tab because the number of issues is not expected to exceed a manageable amount that can simply be noted here. 

## General

* Create a version # for reference of stability, issues, and updates
* Change behavior when http requests return codes outside of 200
* Allow resizing of text fields and automatic resizing of all objects when resizing the window
* Allow each tab to have savable configurations where applicable
* Allow the text size to be configurable
* Update the CollapsibleFrame, adding a parameter to start collapsed
* Setup the install script to simplify install command
* Change the installation process to specify configurations like logging level, installation location, .etc
* Create a better icon and use icon for app header and Windows Taskbar
* Create a new tool (Webwriter) - Generate html tagsRemove repetitive creation of html tags with a template to build those faster, and provide the user with the html for it to simply copy/paste(/test maybe). Initial idea: 
  * Select an excel file to import with all specific text, links, sources, .etc
  * Select object (table, list, etc) to create
  * Enter style and other attributes applied for the specific tab (table, tr, td, li, ul, etc)
  * Select where the text, links, sources go within the tags based on the columns
* Create a new tool (Webchecker) - Verify different aspects of a website. Initial ideas:
  * Verify all links (external and internal) are valid and provide 200 responses 
  * Verify header/footer matches across the website (links/images within the headers/footers included)
  * Verify that any file(s) [images/pdfs/etc listed in an excel file or directory] are linked somewhere within the website (similar to scrapping for the first instance of each file) 

## Long term

* Learn and utilize professional standards (i.e. naming, project structure, .etc)
* Implement better libraries, data structures, and algorithms where applicable
* Ensure styling is on par with today's applications for Windows and Mac OS
* Develop python tests and upgrade test site to be robust

## Webscrapper

* Allow for an excel file of search terms to be used rather than a delimiter and allow for the delimiter to be searched by using '++'
* Allow for only 1 page to be searched (would assist with checking for testing more than anything)
* Options:
  * Sort results displayed and/or exported
  * Maintain history across uses until user clears it
  * Specify tags to search
  * Restrict urls search based on a term
  * Display the full tag the found item is enclosed within
  * Ignore directory

## Webmapper

* Ensure relative paths are accounted for appropriately (currently cases like '../../' may not be)
* Allow for link alias to be accounted for (redirects and such should be recognized as the landing url)
* Add clearer status tracking (a progress bar or list of URLs to review)
* Increase performance where possible (initial idea is using chain for list searches)
* Ensure consistent use for 'http' or 'https' based on initial url
* Options:
  * Build off of another file/the current file
  * Allow timeout configurations (similar to Webscrapper)
  * Start with a different URL than the home/base url
  * Map the website, showing the shortest path to reach each page, starting from the home screen, noting any pages that cannot be reached

## Admin

* Options: 
  * Delete the log file on close/open (for configurations)
  * Start/Stop logging altogether (to be saved when reloading the application)

# Issues 

## Tabs

* Any tabs can be over-scrolled (for lack of better words) when the window is expanded too much. Mainly the admin tab, but if the window is expanded too much, the tab may no longer be at the top left of the window due to the configuration of Tkinter Canvas.

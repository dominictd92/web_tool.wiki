***Currently sporadically in development***

This is a list of all upcoming updates and issues to be resolved. I will not be using the issues tab because it is not expected to exceed a manageable amount that can simply be noted in here. 

# Updates

## General

* Create a version # for reference of stability, issues, and updates
* Change behavior when http requests return codes outside of 200
* Allow resizing of text fields and automatic resizing of all objects when resizing the window
* Allow each tab to have savable configurations where applicable
* Allow the text size to be configurable
* Allow CollapsibleFrames to start as collapsed
* Setup the install script to simplify install command
* Change the installation process to specify configurations like logging level, installation location, .etc
* Create a better icon
* Create a new tool (Webwriter) - Generate html tagsRemove repetitive creation of html tags with a template to build those faster, and provide the user with the html for it to simply copy/paste(/test maybe). Initial idea: 
  * Select an excel file to import with all specific text, links, sources, .etc
  * Select object (table, list, etc) to create
  * Enter style and other attributes applied for the specific tab (table, tr, td, li, ul, etc)
  * Select where the text, links, sources go within the tags based on the columns

## Long term

* Learn and utilize professional standards (i.e. naming, project structure, .etc)
* Implement better libraries, data structures, and algorithms where applicable
* Ensure styling is on par with today's applications for Windows and Mac OS
* Develop python tests and upgrade test site to be robust

## Webscrapper

* Options:
  * Sort results displayed and/or exported
  * Maintain history across uses until user clears it
  * Specify tags to search
  * Restrict urls search based on a term
  * Display the full tag the found item is enclosed within
  * Ignore directory
  * Check with case sensitivity

## Webmapper

* Ensure relative paths are accounted for appropriately
* Add clearer status tracking (a progress bar or list of URLs to review)
* Review to find ways to increase performance (initial idea is using chain for list searches)
* Ensure consistent use for http or https based on initial url
* Options:
  * Build off of another file/the current file
  * Allow timeout configurations (similar to Webscrapper)
  * Start with a different URL than the home/base url

## Admin

* Remove "Refresh Location" button
* Complete "Clear Log" functionality
* Complete "Delete Log" functionality

# Issues 

## Admin Tab

* The information on the Admin tab is in an irregular position and scrollable

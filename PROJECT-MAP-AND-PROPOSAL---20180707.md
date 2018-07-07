# PROJECT TITLE
- "Your Destination. One Page."
- deployment website = "www.mydestinationnow.com"

## TEAM MEMBERS for Team "SUPER DUPER"
- Dheepa
- Shaun
- Singhe
- Andrew

## PROJECT DESCRIPTION
When people are on the road, or looking to find out something about a particular destination,
they often look to Google, Wikipedia, and many other places to search the info.  
Use cases: 
1. Travellers looking for quick info
1. Sales folks looking to connect with their customers quickly
1. People looking to just learn more about a particular city/region

- the concept is to rapidly consolidate essential information about the destination for the User 
- motivation for the project is to save people time and rapidly acquire knowledge
- this program will essentially do ONE thing and one thing only really well:
        -->  that is: to automagically create the BEST ONE-PAGER on a given location in one click.
- the ONE-PAGER would include: (1) Wikipedia summary
                               (2) weather
                               (3) population
                               (4) current time/time zone
                               (5) local current news
                               (6) etc.....
- the User could then have the option to email the one-pager to themselves by email as a PDF

## SKETCH OF FINAL PRODUCT
- to follow

## APIs TO BE USED
* GeoNames (for cities and countries info)
* Wikipedia (for summary/overview of city/region selected)
* TripExpert API (for more travel-oriented info for selected cities)
* Google API (to email PDF one-pager back to user)


## ROUGH BREAKDOWN OF TASKS
* frontend (Dheepa and Singhe)
* backend (Shaun and Andrew)

================================================================================
## PSEUDOCODE for Minimum Viable Product (MVP)

+ User enters city (input validation field), and country (drop-down list of all countries)
+ User then presses a SUBMIT button to begin search
+ Program returns possible locations from a call to GeoNames db via AJAX
+ User selects city
+ The one-pager is then generated on a new HTML page (for desktop); and maybe categories on mobile
+ The one-pager would return information fields from GeoNames (e.g. weather) and Wikipedia (e.g. summary)
+ Firebase db and "lists" could include country flags, TripExpert info
+ User then presses button to email one-pager in PDF format to themselves
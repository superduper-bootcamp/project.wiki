# PROJECT TITLE
- "Your Destination. Your Information."
- deployment website = "www.mydestinationnow.com"

## TEAM MEMBERS for Team "SUPER DUPER"
Dheepa, Shaun, Singhe, Andrew

## PROJECT DESCRIPTION
When people are travelling, or looking to find out something about a particular destination,
they often look to Google, Wikipedia, TripAdvisor and many other disparate places to search the info.  

The problem(s) that we are attempting to solve is really one of a "human" nature.  In other words, we are trying to help people identify with their chosen destination of interest in as few clicks as possible. 

The CONCEPT is to rapidly consolidate essential information about the destingation for the user.
The MOTIVATION for the project is to educate people, save people time, and automate their searching.

## TARGET AUDIENCE / USE CASES

1. Travellers looking for quick info, top things to do, places to eat
1. Business folks looking to connect with their customers quickly
1. Individuals looking to just learn more about a particular city/region (e.g. caves in Thailand, the 

- the concept is to rapidly consolidate essential information about the destination for the user 
- motivation for the project is to save people time and automate their searching
- the type of information fed back to the user will be based on preferences checked off at time of city selection
- information could include:   (1) Wikipedia summary
                               (2) weather
                               (3) population
                               (4) current time/time zone
                               (5) selected TripExpert/TripAdvisor info elements
- the user could then have the option to email the info to themselves by email as a PDF

## SKETCH OF FINAL PRODUCT
- to follow

## APIs TO BE USED
* GeoNames (for cities and countries info)
* Wikipedia (for summary/overview of city/region selected)
* TripExpert API (for more travel-oriented info for selected cities) ?
* TripAdvsior API ?
* Google API (to email PDF one-pager back to user)


## ROUGH BREAKDOWN OF TASKS
* mobile-responsive frontend (Dheepa and Singhe)
* backend (Shaun and Andrew)

***

## PSEUDOCODE for Minimum Viable Product (MVP)

+ User enters city (input validation field), and country (drop-down list of all countries)
+ User then presses a SUBMIT button to begin search
+ Program returns possible locations from a call to GeoNames db via AJAX
+ User selects city and preferences for info required
+ The information is then presented on a new HTML page (for desktop); and maybe categories on mobile
+ The page would return information fields from GeoNames (e.g. weather) and Wikipedia (e.g. summary)
+ Firebase db and "lists" could include country flags, TripExpert info
+ User then presses button to email information in PDF format to themselves
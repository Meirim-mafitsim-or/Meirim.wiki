## Name
Create Shabbos Event

## Description
The admin creates a new Shabbos event

## Actors
Admin

## Preconditions
- the user is logged in
- the user has the right permissions

## Basic Flow
1. The admin opens the create Shabbos event page
2. The admin fills the form and specifies the settlement, the settlement coordinator and more detailes
3. The admin clicks the create button
4. Shabbos event with registration page is created and saved in the database
5. The admin is redirected to the new Shabbos event page

## Alternative Flows
- The admin can cancel the form and return to the previous page
- The admin can view a preview before creating the Shabbos event page

## Postconditions
- the Shabbos event is saved in the database
- Shabbos event registration page is created and published

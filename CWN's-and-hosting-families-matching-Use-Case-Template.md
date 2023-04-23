## Name
CWN's and hosting families matching

## Description
given a list of CWNs and a list of hosting families, match them based on their preferences

## Actors
Admin, Settelment Coordinator, Hosting Family

## Preconditions
- the user is logged in
- the user has the right permissions
- existing Shabbos event
- existing CWNs list and their needs
- existing hosting families list and their preferences that registered for the Shabbos event
- the families list got approved by the settlement coordinator

## Basic Flow
1. The admin or settlement coordinator opens the CWNs and hosting families matching page and selects the Shabbos event
2. The admin or settlement coordinator sees the list of hosting families and their preferences
3. For each hosting family:
    1. the admin or settlement coordinator can see the list of CWNs sorted by match for the family's preferences or a hosting history with the family
    2. The admin or settlement coordinator can select the CWNs that will be hosted by the family for the Shabbos event
4. The admin or settlement coordinator can save the matching
5. the match is stored in the database
6. The system sends a message to the hosting families
7. The system sends a message to the CWNs parents

## Alternative Flows
- The admin or settlement coordinator can cancel the matching and return to the previous page

## Postconditions
- the matching is saved in the database
- the matching is sent to the hosting families
- the matching is sent to the CWNs parents

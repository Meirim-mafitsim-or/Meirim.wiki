
## Name 
Updating Shabbat details
## Brief Description
The user will be able to update Shabbat details such as: placement of campers, special needs, cancellation or addition of a host family, etc.
The host families will receive these updates through the messaging system.
Also, the database will be updated accordingly.

## Actors
The association, settlement coordinator, hosting family’s messaging system, DB.

## Preconditions
- the user is logged in
- the user has the right permissions
- existing Shabbat event

## Basic Flow 
- The user enters the specific Shabbat.
- The user updates the Shabbat details.
- The user chooses which of the families should be sent the update message.
- The messaging system sends the message.

## Exception Flows
If the user selects a family that is not in the database of families under the current Shabbat, he will receive an error message and will not be able to send the message.
## Post Conditions 
The details are updated on the website and the message is sent to the relevant host families.
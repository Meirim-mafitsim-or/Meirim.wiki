
## Name 
Cancellation or confirmation of registration

## Brief Description
The settlement coordinator will be able to cancel or create a registration of a host family.
In addition, he will be given the opportunity to complete necessary details and write the notes.

## Actors
settlement coordinator, Admin DB

## Preconditions
- the user is logged in and have the right permissions

## Basic Flow 
- The user enters the specific Shabbat that he is responsible for.
- The user chooses the option - host families 
- The user adds a new family or cancels a registered family
- The DB is updated accordingly
## Exception Flows
If the settlement coordinator tries to register as a new family a family that is already registered, he will receive an error message and the operation will not be carried out.
## Post Conditions 
Host family registration/cancellation is successfully completed.
DB has been updated.

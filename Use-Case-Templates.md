# Cancellation or confirmation of registration use case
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

# Contact Association Use Case Template
## Name
Contact association

## Description
hosting family can contact the association and ask for information and help by filling a form

## Actors
Hosting Family

## Basic Flow
1. The hosting family opens the contact association page
2. The hosting family fills the form
3. The hosting family clicks the send button
4. The hosting family gets a confirmation message
5. Message is sent to the association

## Alternative Flows
- The hosting family can cancel the form and return to the previous page

## Postconditions
- the message is sent to the association
- the hosting family gets a confirmation message

# Create Shabbat Event Use Case
## Name
Create Shabbat Event

## Description
The admin creates a new Shabbat event

## Actors
Admin

## Preconditions
- the user is logged in
- the user has the right permissions

## Basic Flow
1. The admin opens the create Shabbat event page
2. The admin fills the form and specifies the settlement, the settlement coordinator and more detailes
3. The admin clicks the create button
4. Shabbat event with registration page is created and saved in the database
5. The admin is redirected to the new Shabbat event page

## Alternative Flows
- The admin can cancel the form and return to the previous page
- The admin can view a preview before creating the Shabbat event page

## Postconditions
- the Shabbat event is saved in the database
- Shabbat event registration page is created and published

# CWN's and hosting families matching Use Case
## Name
CWN's and hosting families matching

## Description
given a list of CWNs and a list of hosting families, match them based on their preferences

## Actors
Admin, Settelment Coordinator, Hosting Family

## Preconditions
- the user is logged in
- the user has the right permissions
- existing Shabbat event
- existing CWNs list and their needs
- existing hosting families list and their preferences that registered for the Shabbat event
- the families list got approved by the settlement coordinator

## Basic Flow
1. The admin or settlement coordinator opens the CWNs and hosting families matching page and selects the Shabbat event
2. The admin or settlement coordinator sees the list of hosting families and their preferences
3. For each hosting family:
    1. the admin or settlement coordinator can see the list of CWNs sorted by match for the family's preferences or a hosting history with the family
    2. The admin or settlement coordinator can select the CWNs that will be hosted by the family for the Shabbat event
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

# Exporting reports Use Case
## Name
Exporting reports
## Brief Description
The user wants to export reports on the activities and families of the association from the website. The administrator will be able to view data on previous Sabbaths, previous placements, data on registered families, etc.
## Actors
Association Admin
## Pre-Conditions
* The user must be logged into the website for have appropriate permissions to access the reports.
## Basic Flow
1.	The user navigates to the reports section of the website.
2.	The user selects the type of report they want to generate.
3.	The user selects any filters or criteria they want to apply to the report (e.g. date range, specific Shabbat or family).
4.	The user clicks the "Generate Report" button.
5.	The website generates the report based on the selected filters and criteria.
## Extended Flow
1.	The user clicks the "Export" button.
2.	The website generates the file and prompts the user to download it.
3.	The user downloads the file to their device.
## Exception Flow
1.	The user does not have appropriate permissions to access the reports
2.	The website presents an error message and direct the user to the appropriate administrator to request access.
## Post Conditions
* The user should be able to access and download the reports.
* The downloaded reports should be accurate and up-to-date.

# Login Use Case
## Name
Login

## Description
The user logs in to the system

## Actors
User

## Preconditions
- the user is registered in the system

## Basic Flow
1. The user opens the login page
2. The user enters his username and password
3. The user clicks the login button
4. The user press the login button
5. The system verifies the user identity
5. The user is redirected to the home page

## Alternative Flow
- the user can choose to authenticate using a google account 

## Exception Flows
- The user enters a wrong username or password
    - The user gets an error message
    - The user can try again up to 5 times in a row
    - If the user fail to authenticate 5 times in a row, he will be forced to wait for 5 minutes before trying again

## Postconditions
- the user is logged in to the system and can access the system's features that he have access to

# Register for Shabbat Event Use Case
## Name
Register for Shabbat Event

## Description
The hosting family registers for a Shabbat event

## Actors
Hosting Family

## Basic Flow
1. The hosting family opens the Shabbat event registration page
2. The hosting family fills the form
3. The hosting family clicks the register button
4. The hosting family gets a confirmation message

## Alternative Flows
- The hosting family can cancel the form and return to the previous page
- The hosting family can get information about the Shabbat event and the association

## Postconditions
- the hosting family is registered for the Shabbat event
- the hosting family gets a confirmation message

# Send SMS to a Family Member Use Case
## Name
Send SMS to a Family Member
## Brief Description
The purpose of the use case is to allow the admin of the association to update the families registered for the relevant Shabbat with updates about the details of the Shabbat, placement of a CWN, details of the CWN and important updates regarding it.
## Actors
Association Admin
## Goal
To send an SMS message to a registered family member of the association.
## Pre-Conditions
* Association admin is logged in to the website.
* Family member is registered with a Shabbat and has provided their phone number.
## Basic Flow
1.	Association admin navigates to the "Family Members" section of the relevant Shabbat page.
2.	Association admin selects the registered family member they wish to send an SMS message to
3.	Association admin selects the option to send a SMS message to the selected family member
4.	System displays a form for composing the SMS message
5.	Association admin enters the message content and clicks "Send"
6.	System sends the SMS message to the registered phone number of the selected family member
7.	System displays a confirmation message indicating that the SMS message was sent successfully.
## Alternate-Flows
1.	Association admin navigates to the "Shabbat" page of the website
2.	Association admin selects "update details"
3.	Association admin selects the option to send a SMS message to the families member of the Shabbat.
4.	The system displays an automatically written message with the Shabbat information that is updated in the system.
5.	Association admin clicks "Send"
6.	System sends the SMS message to the registered phone number of the selected families member
7.	System displays a confirmation message indicating that the SMS message was sent successfully.
## Post Conditions
The selected family member receives the SMS message sent by the association member.

# Updating Shabbat details Use Case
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


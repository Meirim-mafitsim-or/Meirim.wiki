## Name  - Exporting reports
Brief Description -  The user wants to export reports on the activities and families of the association from the website. The administrator will be able to view data on previous Sabbaths, previous placements, data on registered families, etc.
Actors – Association Admin
## Pre-Conditions  - 
* The user must be logged into the website for have appropriate permissions to access the reports.
* The website must have functionality to generate and export reports – to connect to the association DB.
## Basic Flow – 
1.	The user navigates to the reports section of the website.
2.	The user selects the type of report they want to generate.
3.	The user selects any filters or criteria they want to apply to the report (e.g. date range, specific Shabbat or family).
4.	The user clicks the "Generate Report" button.
5.	The website generates the report based on the selected filters and criteria.
## Extended Flow – 
1.	The user clicks the "Export" button.
2.	The website generates the file and prompts the user to download it.
3.	The user downloads the file to their device.
## Alternate-Flows – 
8.	Association admin navigates to the "Shabbat" page of the website
9.	Association admin selects "update details"
10.	Association admin selects the option to send a SMS message to the families member of the Shabbat.
11.	The system displays an automatically written message with the Shabbat information that is updated in the system.
12.	Association admin clicks "Send"
13.	System sends the SMS message to the registered phone number of the selected families member
14.	System displays a confirmation message indicating that the SMS message was sent successfully.
## Exception Flow – 
1.	The user does not have appropriate permissions to access the reports
2.	The website presents an error message and direct the user to the appropriate administrator to request access.
## Post Conditions –  
* The user should be able to access and download the reports.
* The downloaded reports should be accurate and up-to-date.


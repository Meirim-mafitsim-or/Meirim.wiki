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

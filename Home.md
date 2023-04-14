
# REQUIREMENTS DOCUMENT

## 1. GENERAL
### 1.0 terminology

- CWN - Children With Needs

### 1.1 Project Description

A project for the "Meirim" association. In this project, we will build a website that will allow families to register for a hospitality weekend, thus allowing the association to coordinate the participant CWNs placements accordingly. Until now, the management of the weekends was carried out through communication through WhatsApp, without saving history or organizing the assignment.

#### 1.1.1 Purpose

Our goal is to build an easy-to-use website that will be used by a number of officials who take part in these weekends. We would like the site to be easy to maintain after it is delivered to the client.

#### 1.1.2 Assumptions and Constraints

##### Assumptions

- Availability of a free DB to start the project with the possibility of paid expansion.
- The availability of SMS/mail notification system that can be used
- Easy interfacing to an existing DB that holds the details of the association's trainees.

##### Constraints

- The end date of the project is predetermined.
- The site should be easy to maintain for non-technological clients.

#### 1.1.3 Interfaces to External Systems

- Firebase – for hosting and storage services.
- Excel tables are existing.
- API for send SMS/mail automatically.

#### 1.1.4 Actors in the system
- Admin - association representative in the system, grants permissions, manages CWN's and creates Shabbats.
- Settlement coordinator - settlement Shabbat coordinator, manages a specific Shabbat, pair families with CWNs and edit Shabbat details.
- Hosting family - can register to an Shabbat and get notified when a CWN is assigned for them to host.


### 1.2 Use Case Diagram
![MeirimUseCase](https://user-images.githubusercontent.com/12383069/229878981-04cf0ceb-f708-40c9-82ee-6a7f5a8c542c.svg)

## 2. FUNCTIONAL REQUIREMENTS

### 2.1 Authentication

Authentication is required for two users on the site - the association and settlement coordinator. The verification will be done using the email with which the registration was made and a password.

### 2.2 DB
- The site will be built based on information saved in the DB. Authorized users will be able to view reports and perform queries in the interface.
- Registrations made in the past and previous placements will be saved in the DB for history use.

### 2.3 Contact

In the website will be the platform for the families to contact the association and vice versa. The association will be given the opportunity to send SMS messages using an API.


### 2.4 Families Experience
Families will not have to register on the website or log in. Registration for Shabbat will be done in a simple way - a short form with defined and explained steps.

### 2.5 Unique Registration Pages
The admin should be able to create a unique registration page for each Shabbat, which can be shared with families to register for the Shabbat. The registration page should include Shabbat details, registration form, and confirmation page. The admin should be able to customize the registration page look and content.

### 2.6 Admin Interface
The website will include an admin interface that allows authorized users to manage Shabbats and view reports. The admin should be able to create new Shabbats, add/edit Shabbat details, and delete Shabbats as needed. The admin interface should also provide the ability to manage user accounts and access permissions. The admin interface should also provide the ability to manage CWNs information.

### 2.7 Settlement Coordinator Interface
The website will include a settlement coordinator interface that allows authorized users to manage Shabbats, pair hosting families with CWNs, and track CWN placements. The interface should provide the ability to view CWN information and manage family placements

## 3. NON-FUNCTIONAL REQUIREMENTS

### 3.1 Capacity

The system should be able to handle 500 users without performance deterioration.

### 3.2 Page Load

Each page will take up to 3 seconds to load (due to DB access).

### 3.3 Ease of Use

The site will be easy for users who understand Hebrew and English thanks to a large font and guided steps when performing actions.

### 3.4 User Interface
the system will have the official organization colors
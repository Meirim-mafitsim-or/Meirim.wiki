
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

Two users (association and settlement coordinator) will be authenticated using email and password.

### 2.2 DB
The site will be based on information saved in the DB, and authorized users will be able to view reports and perform queries in the interface. Past registrations and placements will be saved in the DB for historical use.

### 2.3 Contact

Families and the association can contact each other through the website. The association can also send SMS messages using an API.

### 2.4 Families Experience
Families can register for Shabbat in a simple way through a short form without logging in.

### 2.5 Costume Registration Pages
The admin can create a costume registration page for each Shabbat with customizable content.

### 2.6 Admin Interface
Authorized users can manage Shabbats, view reports, create new Shabbats, edit details, and manage user accounts and access permissions. They can also manage CWNs information.

### 2.7 Settlement Coordinator Interface
Authorized users can manage Shabbats, pair hosting families with CWNs, and track CWN placements. They can also view CWN information and manage family placements.

### 2.8 Language support
the site will support Hebrew and English languages

## 3. NON-FUNCTIONAL REQUIREMENTS

### 3.1 Capacity

The system should be able to handle 500 users without performance deterioration.

### 3.2 Page Load

Each page will take up to 3 seconds to load (due to DB access).

### 3.3 Registration of host families
Registration of host families registration will be achieved by after two clicks.

### 3.4 User Interface
the system will have the official organization colors
# smart event management system

## 📌 project description

this project is a **smart event management system** developed using **mysql**. it helps event organizers manage events, venues, attendees, ticket bookings, and payments efficiently.

the system supports various sql features like:

* crud operations
* joins
* aggregate functions
* subqueries
* window functions
* case statements

---

## 🎯 objective

to design and implement a database system that allows:

* managing events and venues
* handling attendee registrations and ticket bookings
* tracking payments and revenue
* generating useful reports and insights

---

## 🛠️ technologies used

* mysql (database)
* sql (queries)

---

## 🗂️ database schema

### tables used:

1. events
2. venues
3. organizers
4. attendees
5. tickets
6. payments

### relationships:

* events → venues (many-to-one)
* events → organizers (many-to-one)
* tickets → events (many-to-one)
* tickets → attendees (many-to-one)
* payments → tickets (one-to-one)

---

## ⚙️ functionalities

### 1. crud operations

* insert, update, delete, and retrieve data from all tables

### 2. filtering & conditions

* using where, having, limit

### 3. sql operators

* and, or, not

### 4. sorting & grouping

* order by, group by

### 5. aggregate functions

* sum, avg, count, max, min

### 6. joins

* inner join
* left join
* right join

### 7. subqueries

* nested queries for advanced filtering

### 8. date & time functions

* extract month
* calculate days difference
* format date

### 9. string functions

* upper(), trim(), ifnull()

### 10. window functions

* rank()
* running total
* cumulative sum

### 11. case statements

* categorize events based on demand
* classify payment status

---

## 📊 sample queries included

* upcoming events in a specific city
* top 5 revenue generating events
* attendees who booked in last 7 days
* events not fully booked
* revenue per event
* highest attendee event

---

## 🔐 constraints

* primary keys for all tables
* foreign keys for relationships
* prevents duplicate bookings for same attendee and event

---

## 🚀 how to run

1. create database
2. run table creation queries
3. insert sample data
4. execute sql queries

---

## 📌 conclusion

this project demonstrates strong understanding of **database design and advanced sql concepts**. it can be extended into a full web application using frontend and backend technologies.

---



---


# Seed Data

A set of initial data used to fill a database prior to its use in a live setting is known as "seed data." In software development, this information is essential for several reasons, such as testing, development, and demonstration.

**Sample Data:**

### 1. Users Collection
**Schema:**
```json
{
  "_id": "String",
  "Name": "String",
  "Email": "String",
  "Password": "String",
  "Phone": "String"
}
```
 
### 2. Destinations Collection
**Schema:**
```json
{
  "_id": "String",
  "Name": "String",
  "Description": "String",
  "Country": "String"
}
```
 
### 3. Trips Collection
**Schema:**
```json
{
  "_id": "String",
  "DestinationID": "String",
  "StartDate": "Date",
  "EndDate": "Date",
  "Field": "String"
}
```
 
### 4. Bookings Collection
**Schema:**
```json
{
  "_id": "String",
  "UserID": "String",
  "TripID": "String",
  "FlightID": "String",
  "BookingDate": "Date",
  "Status": "String"
}
```
 
### 5. Flights Collection
**Schema:**
```json
{
  "_id": "String",
  "Airline": "String",
  "DepartureTime": "String", 
  "ArrivalTime": "String",   
  "DepartureAirport": "String",
  "ArrivalAirport": "String",
  "Price": "Number"
}
```
 
### 6. Activities Collection
**Schema:**
```json
{
  "_id": "String",
  "DestinationID": "String",
  "Name": "String",
  "Description": "String",
  "Type": "String"
}
```
 
### 7. Reviews Collection
**Schema:**
```json
{
  "_id": "String",
  "UserID": "String",
  "TripID": "String",
  "Rating": "Number",
  "Comments": "String",
  "Date": "Date"
}
```
 
### 8. Payments Collection
**Schema:**
```json
{
  "_id": "String",
  "BookingID": "String",
  "FlightID": "String",
  "Amount": "Number",
  "PaymentDate": "Date",
  "PaymentMethod": "String"
}
```
 
### 9. Packing Checklists Collection
**Schema:**
```json
{
  "_id": "String",
  "UserID": "String",
  "TripID": "String",
  "ItemName": "String",
  "Status": "String"
}
```

 
# Instructions for Loading Test Data into MongoDB
 
## Overview
 
This document provides detailed instructions on how to import the provided JSON seed data into a MongoDB database. This process is essential for setting up a controlled testing environment, ensuring that testing does not occur on production data.
 
## Prerequisites
 
- **MongoDB Installation**: Ensure that MongoDB is installed on your system. If not, download and install it from [MongoDB's official site](https://www.mongodb.com/try/download/community).
- **MongoDB Tools**: Make sure that MongoDB command line tools are installed, specifically `mongoimport`, which is used for importing data.
 
## Seed Data File
 
The seed data for this project is contained in a JSON file named [`sample_travel_data.json`](https://github.com/srikarmiriyala/GDPProject-02/blob/main/sample_travel_data.json). This file includes collections such as users, destinations, trips, bookings, flights, activities, reviews, payments, and packing checklists.
 
## Importing Seed Data
 
Follow these steps to import the seed data into your MongoDB database:
 
1. **Open your command line interface (CLI)**:
   - Windows: Open Command Prompt or PowerShell.
   - macOS/Linux: Open Terminal.
 
2. **Navigate to the directory containing the JSON file**:
   - Use the `cd` command to change to the directory where `sample_travel_data.json` is located.
 
3. **Create or use an existing MongoDB database**:
   - You can create a new database or use an existing one. For this example, we will create/use a database named `travelDatabase`.
   - Command to use the database: `use Travel-Buddy` 
   - mongosh "mongodb+srv://cluster-travelbuddy.tzel0z7.mongodb.net/" --apiVersion 1 --username admin , this will be the connection String to our 
     database. You will be prompted for the password for the Database User, admin.
 
4. **Import the data using `mongoimport`**:
   - Run the following command to import the JSON file into your MongoDB database. Adjust the file path as necessary.
 
   ```bash
   mongoimport --db Travel-Buddy--collection users --file /path/to/sample_travel_data.json --jsonArray
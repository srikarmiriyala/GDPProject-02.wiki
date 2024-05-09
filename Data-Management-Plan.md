# Data Management Plan (Iteration 1):

### **Data Management Plan for Flight Buddy:**

### **Relationships Between Tables:**

1. **User to Booking: One-to-Many**
    * This relationship is appropriate as a single user can make multiple bookings (trips, flights).

2. **Booking to Trip: Many-to-One**
    * Each booking can include one or potentially no trips (in case of standalone flight bookings). This should possibly be a One-to-Zero-or-One relationship if bookings can exist without a trip (just a flight).

3. **Booking to Flight: Many-to-One**
    * Each booking can include one or potentially no flights (in case of standalone trip bookings). Similar to trips, this should possibly be a One-to-Zero-or-One relationship if bookings can exist without a flight.

4. **Trip to Destination: Many-to-One**
    * Many trips can go to the same destination. This relationship correctly implies that a destination can host multiple trips, which is typical in travel apps.

5. **Booking to Payment: One-to-One**
    * Typically, each booking would have a single payment associated with it. However, if partial payments or multiple payment methods per booking are allowed, this might need to be changed to One-to-Many.

6. **User to Review: One-to-Many**
    * A user can write multiple reviews, but each review is associated with only one user. This is accurate for user-generated content.

7. **Trip to Review: One-to-Many**
    * A trip can have multiple reviews from different users. This relationship is appropriate for collecting feedback on specific trips.

### **Initial Security Measures:**

**Access Control:**
- Deploy role-based access control (RBAC) to limit access to sensitive information according to user roles.
- Enforce robust authentication and authorization protocols to validate users and manage their access privileges.

**Data Encryption:**
- Utilize advanced encryption algorithms to encrypt sensitive data, including passwords and payment details.
- Employ SSL/TLS encryption for secure transmission of data over networks, thwarting potential eavesdropping attempts.
- Implement encryption technologies provided by the database management system to secure data at rest.

### **Mapping of Functional Requirements to Data Storage:**

1. **User Registration and Profiles:**
   - Store user profile data including username, email, password (encrypted), profile picture, and preferences.

2. **Destination Planning and Selection:**
   - Store destination data including destination name, description, images, attractions, and weather information.

3. **Flight Planning and Selection:**
   - Store flight data including departure/destination airports, dates/times, airlines, flight numbers, seat availability, and prices.

4. **Interactive Maps and Itinerary Creation:**
   - Use destination data for interactive maps and itinerary creation features.

5. **Detailed Flight Guides:**
   - Utilize flight data to provide detailed flight guides for exploring destinations and airlines.

6. **Real-time Booking and Payment Confirmation:**
   - Store user flight reservations and payment information (encrypted) securely.

7. **Calendar View for Flight Details:**
   - Utilize stored flight data to display flight details and schedules in a calendar view for planning.

8. **Search and Filter Functionality:**
   - Utilize stored destination and flight data for search and filter functionality for flight options.

![](https://github.com/srikarmiriyala/GDPProject-02/blob/main/ERDiagram.jpeg)
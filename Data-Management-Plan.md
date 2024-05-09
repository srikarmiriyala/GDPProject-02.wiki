# Data Management Plan (Iteration 1):

### **Data Management Plan for Flight Buddy:**

**Relationships Between Tables:**

* **User to Booking:** One-to-Many (One user can have multiple bookings)
* **Booking to Trip:** Many-to-One (Many bookings can include the same trip)
* **Booking to Flight:** Many-to-One (Many bookings can include the same flight)
* **Trip to Destination:** Many-to-One (Many trips can go to the same destination)
* **Booking to Payment:** One-to-One (Each booking has one payment)
* **User to Review:** One-to-Many (A user can write multiple reviews)
* **Trip to Review:** One-to-Many (A trip can have multiple reviews)


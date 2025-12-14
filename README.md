# 🍋 Little Lemon Restaurant Management System

<!-- A complete restaurant management system for **Little Lemon**, a Mediterranean fast-food restaurant. This project is part of the **Meta Database Engineer Certificate** on Coursera and demonstrates **database design, stored procedures, and data analysis** using MySQL  -->

---

## 📌 Project Overview

The **Little Lemon Restaurant Management System** allows the management of:

- Table bookings & reservations
- Customer orders
- Menu management
- Employee assignments
- Data-driven reporting

The project uses **MySQL** for database operations and  interactive data visualization.

---



##  Installation & Setup

1. **Install MySQL**  
   - Download and install [MySQL](https://dev.mysql.com/downloads/) if not installed.

2. **Download SQL File**  
   - Get `LittleLemonDB.sql` from the repository.

3. **Import Database**  
   - Open MySQL Workbench → `Server > Data Import`  
   - Select `Import from Self-Contained File` → load `LittleLemonDB.sql`  
   - Click **Start Import** to create tables and stored procedures

4. **Verify Setup**  
   - Confirm tables and procedures exist and are populated with sample data.

---

##  Stored Procedures

The system uses stored procedures for core operations. All procedures are included in `LittleLemonDB.sql`.

### **1. GetMaxQuantity()**
Retrieves the maximum quantity of a menu item ordered.

```sql
CALL GetMaxQuantity();
```

2. ManageBooking()

>This can be implemented as a wrapper for `AddBooking(),` `UpdateBooking()`, and `CancelBooking()`.

### *3. UpdateBooking()*

Updates the date of an existing booking.
```sql
 CALL UpdateBooking(booking_id, new_date);
```

### *4. AddBooking()*

Adds a new booking to the system.
```sql
CALL AddBooking(new_booking_id, customer_id, booking_date, table_number, staff_id);
```
### *5. CancelBooking()*

Cancels an existing booking.
```sql
CALL CancelBooking(booking_id);
```

### 6. AddValidBooking()

Securely adds a booking only if the table is available.
```sql
    CALL AddValidBooking(booking_date, table_number, customer_id, staff_id);
```
### 7. CancelOrder()

Cancels a specific order by OrderID.
```sql
CALL CancelOrder(order_id);
```
<!-- ###  Data Analysis: -->

<!-- Tableau is used to create visual dashboards for Little Lemon:

Customer Sales – Revenue per customer

Profit Chart – Profit analysis per menu item

Sales Bubble Chart – Visualize sales trends

Cuisine Sales & Profits – Compare cuisine performance

Interactive Dashboard – Key metrics for management

Tableau workbook files are included in TableauWorkbooks/. Screenshots of dashboards are in images/. -->

<!-- ## How to Run 

 #### Install Python dependencies:
```
pip install mysql-connector-python jupyter
```

Start **MySQL** Server and import `LittleLemonDB.sql`.

Open `main.ipynb` and run Python scripts to interact with the database. -->


 <h3 align="center">Thank you!</h3>
<!-- Open Tableau workbooks to explore dashboards. -->


<!-- About

Capstone project for the Meta Database Engineer Specialization on Coursera. Demonstrates practical application of database management, reporting, and analytics in a restaurant setting -->



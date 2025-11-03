# First-repository
A simple library management that is light in an operating system
 Project Overview
The Library Management System (LMS) is a desktop-based application developed in Visual Basic (VB) to simplify and automate core library operations.  
It helps librarians manage books, members, borrowing, and returning processes efficiently while maintaining accurate database records through phpMyAdmin (MySQL).  

This system reduces paperwork, minimizes human errors, and improves the overall accessibility of library data.
Step 1: Database Setup
1. Open phpMyAdminin your local server (e.g., XAMPP).  
2. Create a new database named `dblibrary`.  
3. Import the provided `dblibrary.sql` file to create tables.  
4. Confirm the tables (`books`, `members`, `transactions`) exist.

Step 2: Configure Visual Basic
1. Open your VB project in Visual Basic.  
2. Add a MySQL reference:  
   - Go to `Project > Add Reference > MySQL.Data.dll`  
   - Or install MySQL Connector/ODBC.  
3. In your code, update the connection string to match your local setup:
   ```vb
   Dim conn As New MySqlConnection("server=localhost;user=root;password=dblibrary;")
   conn.Open()
   Step 3: Run the Application

Launch the project from Visual basic .

Test CRUD operations (Add, Update, Delete, Search).

Check MySQL via phpMyAdmin to verify data updates.

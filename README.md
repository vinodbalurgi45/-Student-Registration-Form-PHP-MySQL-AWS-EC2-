#  Student Registration Form (PHP + MySQL + AWS EC2)

##  Project Overview

The Student Registration Form is a simple web application built using PHP and MySQL that allows users to enter and store student details. The form data is processed on the server and saved in a database. The project is deployed on AWS EC2, demonstrating basic web development and cloud hosting.

---

##  Technologies Used

- **HTML & CSS** – For designing the user interface  
- **PHP** – Handles form submission and server-side logic  
- **MySQL** – Stores student data in the database  
- **Nginx / Apache** – Web server to host the application  
- **AWS EC2** – Cloud platform for deployment  

---

##  Project Architecture

A simple client-server architecture where user data is processed using PHP and stored in a MySQL database.


**Flow:**  
User → Browser → Server → PHP → MySQL Database

<img src="img/arc.png" width="600"/>

#  Implementation Steps
## Step 1 : Create EC2 Instance
Created an **Amazon Linux EC2 instance** and connected using ssh. 
---
ssh -i "vinod-45.pem" ec2-user@ec2-10055-159-1.amazonaws.com
  

<p align="center">
  <img src="img/EC2.png" width="600"/>
</p>

## Step 2: Install Required Packages


```bash
sudo yum update && sudo yum install nginx mysqldb105-server php -y
```

---

Installed Apache, MySQL, PHP, and Git on Ubuntu EC2 to run the Student Registration Form project successfully.

```bash

```

<p align="center">
  <img src="img/install1.png" width="600"/>
</p>

---

### Step 3: Start and Enable Services
sudo systemctl start nginx mysqldb105-server php-fpm
sudo systemctl enable nginx mysqldb php-fpm
sudo systemctl status nginx mysqldb php-fpm

---
Started and enabled Apache and MySQL services to ensure the web server and database run automatically.

<p align="center">
  <img src="img/status.png" width="600"/>
</p>

---

### Step 4: Frontend Development  
cd /usr/share/nginx/html/

sudo vim signup.html

---
The frontend of this project is built using HTML and CSS to create a simple, responsive, and user-friendly student registration form.


<p align="center">
  <img src="img/files.png" width="600"/>
</p>

<p align="center">
  <img src="img/signup.png" width="600"/>
</p>

<p align="center">
  <img src="img/frontend.png" width="600"/>
</p>

---

### Step 7 : ## Backend

The backend is developed using PHP. It handles form submission, collects user input data, and stores the information securely into the MySQL database.
<p align="center">
  <img src="img/submit.png" width="600"/>
</p>

<p align="center">
  <img src="img/backend.png" width="600"/>
</p>



### Step 6 : ## Database

MySQL is used to store student registration data. It includes a database and a table to save user details like name, email, password, and gender.

<p align="center">
  <img src="img/db.png" width="600"/>
</p>

### Database Table Output

The submitted student data is successfully stored inside the MySQL database table.

<p align="center">
  <img src="img/dbtable.png" width="700"/>
</p>

---

## Step 8 : Test the Application

The application was tested by submitting student details through the registration form. The entered data was successfully stored in the MySQL database.

<p align="center">
  <img src="img/output.png" width="600"/>
</p>

---

##  Project Output

The Student Registration Form application was successfully deployed on an AWS EC2 instance. Users can access the form through a web browser, submit student details, and the data is stored in the MySQL database successfully.

### Features Verified
- Form submission works correctly  
- PHP backend processes user data  
- MySQL database stores records successfully  
- Web server hosts the application properly  
- AWS EC2 deployment completed successfully  

---

##  Future Enhancements

- Add student login and authentication  
- Implement form validation  
- Add edit and delete functionality  
- Improve UI using Bootstrap  
- Secure passwords using hashing  
- Deploy with a custom domain and HTTPS  

---

##  Conclusion

This project demonstrates the basics of full-stack web development using PHP and MySQL along with cloud deployment on AWS EC2. It helped in understanding frontend development, backend processing, database connectivity, and server deployment.

---

##  Author

**Vinod Balurgi**  
Student | AWS & Web Development Learner

---
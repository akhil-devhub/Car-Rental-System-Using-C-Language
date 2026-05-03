# 🚗 Car Rental Management System (C++)

A console-based **Car Rental Management System** developed using **C++**, designed to manage car rentals, user authentication, bookings, and rental records.

---

## 📌 Project Overview

The **Car Rental System** is a mini project that allows users to:

* Register and login securely
* View available cars
* Book cars for rent
* Provide cars for rental
* Generate booking records

This system demonstrates core programming concepts like **structures, file handling, and functions in C++**.

---

## 🎯 Aim

To develop a system that manages:

* Car rental operations
* Customer bookings
* Rental records
* User authentication

---

## 🧾 Description

The system starts with a **login/registration module**, allowing only authenticated users to access features.

After login, users can:

* 🚘 View available cars
* 📄 Check car details (model, price, speed)
* 📝 Book a car
* 🔁 Rent out their own car

The system stores data using **file handling**.

---

## ✨ Features

✔ User Login & Registration
✔ Car Listing with details
✔ Booking System
✔ Rent-out feature
✔ File-based data storage
✔ Simple console UI

---

## 🛠 Technologies Used

* **Language:** C++
* **Concepts:**

  * Structures
  * Functions
  * File Handling
  * Conditional Statements
  * Loops

---

## 🧠 Program Structure

### 📦 Structure Used

```cpp id="struct1"
struct Cars {
    string mark[10];
    string model[10];
    string color[10];
    string max_speed[10];
    int price[10];
};
```

---

## 🔄 Modules / Functions

### 🔐 `login()`

* Authenticates user using stored credentials

### 📝 `registration()`

* Creates a new user account

### 🏠 `home()`

* Displays main menu options

### 🚘 `getcar()`

* Shows available cars and allows booking

### 🔁 `rentcar()`

* Allows users to list their car for rent

---

## ⚙️ Working Algorithm

1. Start the program
2. Display menu (Login / Register / Exit)
3. Authenticate user
4. Show dashboard options
5. Display car list
6. Select and book car
7. Store booking details in file
8. Allow renting own car
9. Exit

---

## 📂 Files Used

| File Name          | Purpose                   |
| ------------------ | ------------------------- |
| `records.txt`      | Stores user login data    |
| `Bookings.txt`     | Stores booking details    |
| `lesseeRecord.txt` | Stores rental car details |

---

## ▶️ How to Run

### Step 1: Compile

```bash id="run1"
g++ car_rental.cpp -o car_rental
```

### Step 2: Run

```bash id="run2"
./car_rental
```

---

## 📸 Output

According to the screenshots (pages 22–25 in your document):

* Login & Registration screen
* Menu dashboard
* Car listing table
* Booking confirmation
* Rental form

---

## ✅ Conclusion

This project demonstrates:

* Practical use of **C++ programming**
* File handling for data storage
* Real-world system design
* Menu-driven console applications

---

## 👨‍💻 Team Members


* P. Dheeraj Venkata Sriram
* P. Durga Mahesh
* Ganesh Akhil

---

## 🚀 Future Enhancements

* GUI-based system
* Database integration (MySQL)
* Online booking system
* Payment gateway integration

---

## 📣 Author

**Ganesh Sesha Sai Akhil Koutarapu**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!

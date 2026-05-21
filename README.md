# Router Ride – Bus Reservation System

A simple console-based Bus Reservation System developed in **C programming language**. This project allows users to view available buses, reserve seats, generate travel bills, and manage basic booking details through a menu-driven interface.

---

## 📌 Project Overview

The **Router Ride Bus Reservation System** is designed to automate the manual process of booking bus tickets. It demonstrates the use of:

* Structures in C
* File handling
* Arrays and string manipulation
* Menu-driven programming
* Conditional statements and loops

The system stores passenger and reservation details in text files and provides a basic simulation of real-world ticket booking.

---

## ✨ Features

* View available buses
* Reserve seats
* Store passenger details
* Generate booking bills
* Display destination itineraries
* File-based reservation storage
* Simple console-based UI

---

## 🛠️ Technologies Used

* **Language:** C
* **Compiler:** GCC
* **IDE/Text Editor:** VS Code / Notepad++
* **Operating System:** Windows

---

## 📂 Project Structure

```bash
Router-Ride/
│
├── main.c
├── reservations.txt
├── README.md
└── assets/
    └── screenshots/
```

---

## 🚍 Available Destinations

* Delhi
* Mumbai
* Kolkata
* Chennai
* Bangalore
* Other (custom destination)

---

## ⚙️ Functionalities

### 1. View Available Buses

Displays:

* Bus ID
* Bus Name
* Available Seats

### 2. Seat Reservation

Allows users to:

* Select bus
* Enter number of seats
* Provide passenger details
* Choose destination

### 3. Bill Generation

Calculates fare based on:

* Destination
* Number of seats booked

### 4. Itinerary Display

Shows famous places and food for selected destinations.

---

## 📊 Data Structures Used

### Bus Structure

```c
struct Bus {
    int bus_id;
    char bus_name[50];
    int seats[MAX_SEATS];
    char passenger_names[MAX_SEATS][50];
    char passenger_contacts[MAX_SEATS][15];
    char passenger_destinations[MAX_SEATS][50];
};
```

---

## ▶️ How to Run the Project

### Step 1: Compile the Program

```bash
gcc main.c -o bus
```

### Step 2: Run the Program

```bash
./bus
```

For Windows:

```bash
bus.exe
```

---

## 📷 Sample Output

```text
--- Bus Reservation System ---
1. View Available Buses
2. Reserve Seats
3. Exit
Enter your choice:
```

---

## 📌 Limitations

* Console-based interface only
* No database integration
* No online payment gateway
* Single-user system
* Limited security features

---

## 🚀 Future Enhancements

* GUI-based application
* Online payment integration
* Database connectivity
* Real-time seat updates
* User authentication system
* Mobile/Web application support

---

## 📖 Learning Outcomes

This project helped in understanding:

* File handling in C
* Structures and arrays
* Menu-driven applications
* Reservation system logic
* Basic software development workflow

---

## 👩‍💻 Author

**Simran Tyagi**
BCA 2nd Year
Uttaranchal University

---

## 📚 References

* The C Programming Language – Kernighan & Ritchie
* GeeksforGeeks
* Stack Overflow
* GitHub

---

## 📄 License

This project is for educational purposes only.

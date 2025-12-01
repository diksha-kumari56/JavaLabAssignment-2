# Student Management Application (Java)

A console-based **Student Management System** implemented using
**OOP, Abstract Classes, Interfaces, and Collections Framework (Map, List)** in Java.

This application allows users to efficiently **add, delete, update, search, and view student records** with proper data handling and menu-driven interaction.

---

## 📌 Features

### ✔ Add Student

* Stores roll number, name, email, course, and marks.
* Automatically calculates grade based on marks.

### ✔ Delete Student

* Removes a student using roll number.

### ✔ Update Student

* Completely replaces an existing record using the roll number.

### ✔ Marks Update

* Updates only the marks of a student and recalculates their grade.

### ✔ Search Student

* Finds a student using roll number.

### ✔ View All Students

* Displays all stored records in insertion order.

### ✔ Exit

* Ends the program safely.

---

## 🧠 Object-Oriented Design

### **1. `Person` (Abstract Class)**

* Base class for storing basic information:

  * `name`
  * `email`
* Contains an abstract method `displayInfo()`.

### **2. `Student` (Subclass of Person)**

* Contains:

  * `rollNo` (final)
  * `course`
  * `marks`
  * `grade`
* Auto-grade calculation:

  * A ≥ 90
  * B ≥ 75
  * C ≥ 60
  * D < 60
* Implements `displayInfo()` to show student details.

### **3. `RecordActions` (Interface)**

Defines contract methods:

* `addStudent()`
* `deleteStudent()`
* `updateStudent()`
* `searchStudent()`
* `viewAllStudents()`

### **4. `StudentManager` (Manager Class)**

* Stores student records in a **LinkedHashMap<Integer, Student>**

  * Maintains ordered insertion
  * Prevents duplicate roll numbers

---

## ▶️ How to Run the Program

1. Save the file as:

```
StudentManagementApp.java
```

2. Compile:

```
javac StudentManagementApp.java
```

3. Run:

```
java StudentManagementApp
```

---

## 📂 Sample Menu

```
1.Add 
2.Delete 
3.Update 
4.MarksUpdate 
5.Search 
6.ViewAll 
7.Exit
```

---

## 📘 Sample Output

```
Choose: 1
Roll: 101
Name: Diksha
Email: dk@gmail.com
Course: CSE
Marks: 88
Added
```

---
✅ Screenshots for GitHub
Just tell me!

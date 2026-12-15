# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
Add code here
```
class Details:
    def getName(self):
        self.name = input("Enter name: ")

    def getAge(self):
        self.age = input("Enter age: ")


class Employee(Details):
    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        self.employee_id = input("Enter employee ID: ")
        self.department = input("Enter department: ")

    def displayEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Employee ID: {self.employee_id}")
        print(f"Department: {self.department}")


class Patient(Details):
    def getPatientDetails(self):
        self.getName()
        self.getAge()
        self.patient_id = input("Enter patient ID: ")
        self.disease = input("Enter disease: ")

    def displayPatientDetails(self):
        print("\n--- Patient Details ---")
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Patient ID: {self.patient_id}")
        print(f"Disease: {self.disease}")

emp = Employee()
emp.getEmployeeDetails()

pat = Patient()
pat.getPatientDetails()

emp.displayEmployeeDetails()
pat.displayPatientDetails()
```
## Sample Output
```
Enter name: Kavya
Enter age: 28
Enter employee ID: EMP104
Enter department: Engineering
Enter name: Rohan
Enter age: 42
Enter patient ID: PAT309
Enter disease: Seasonal Flu

Name: Kavya
Age: 28
Employee ID: EMP104
Department: Engineering

Name: Rohan
Age: 42
Patient ID: PAT309
Disease: Seasonal Flu
```


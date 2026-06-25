## Employee Management System

A simple Python-based Employee Management System that demonstrates core Object-Oriented Programming (OOP) concepts such as:

- Constructor
- Destructor
- Encapsulation
- Getter and Setter Methods
- Inheritance
- Method Overriding
- Constructor Overloading (using default arguments)
- super() Function
- issubclass() Function
- Menu-Driven Programming

---

## Features

### Employee Class
- Create Employee objects
- Store employee details
- Private attributes for Employee ID and Salary
- Getter and Setter methods for controlled access
- Display employee information

### Manager Class
- Inherits from Employee
- Adds Department information
- Overrides display() method

### Developer Class
- Inherits from Employee
- Adds Programming Language information
- Overrides display() method

### Encapsulation
Private variables:
- `__employee_id`
- `__salary`

Accessed using:
- `get_employee_id()`
- `set_employee_id()`
- `get_salary()`
- `set_salary()`

### Inheritance
```python
class Manager(Employee):
    pass

class Developer(Employee):
    pass

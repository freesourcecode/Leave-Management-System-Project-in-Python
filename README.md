# Leave Management System Project in Python with Source Code

The **Leave Management System Project in Python** is design using tkinter and graphical user interface(GUI). 

This **Leave Management System** is a desktop application developed using Python Programming Language and SQLite3 Database.

The **Leave Management System** is totally built at admin side and thus only the admin is guaranteed the access. Also, We have Leave Management System PHP Source Code .

It manages all the information about the employee and leave type. Employee can apply for leaves and see if they are approved by manager.

The Database used in this project is SQLite3, In this tutorial, I will teach you on how to create Leave Management System Project in Python with Source Code.

Before you start creating this Leave Management System Project in Python with Source Code., make sure that you have PyCharm IDE and SQLite3 installed in your computer.

By the way if you are new to python programming and you don’t know what would be the the Python IDE to use, I have here a list of Best Python IDE for Windows, Linux, Mac OS that will suit for you. I also have here How to Download and Install Latest Version of Python on Windows.

## How to create Leave Management System Project in Python.

1. **Create a project name**

First when you finished installed the Pycharm IDE in your computer, open it and then create a “project name” after creating a project name click the “create” button.

2. **Create a python file**.

Second after creating a project name, “right click” your project name and then click “new” after that click the “python file“.

3. **Name your python file**.

Third after creating a python file, Name your python file after that click “enter“.

4. **The actual code**.

This is the actual coding on how to create Leave Management System Project in Python, and you are free to copy this code and download the full source code given below.

## Importing Tkinter Module

Tkinter is the standard GUI library for Python. Python when combined with Tkinter provides a fast and easy way to create GUI applications.

```
import tkinter
import tkinter.messagebox as tk
from tkinter.font import Font
```

In the code above, which is for importing tkinter just write 3 line of code.

### Importing the Sqlite3 Module

SQLite is a C library that provides a lightweight disk-based database that doesn’t require a separate server process and allows accessing the database using a nonstandard variant of the SQL query language. (Leave Management System Project in Python)

```
import sqlite3
```
In the code above, which is for importing sqlite just write one line of code.

### Module for the Database

```
conn = sqlite3.connect('leaveDb.db')
cur = conn.cursor()

conn.execute("CREATE TABLE balance (employee_id text,sickleave int,maternityleave int,emergencyleave int)")
conn.execute("CREATE TABLE status (leave_id int,employee_id text,leave text,Date1 text,Date2 text,days int,status text)")
conn.execute('''CREATE TABLE employee (employee_id text,Name text,ContactNumber text,Password text)''')
```

In the code above, which is for the creating a database name “leavedb.db” and have 3 tables created. This are the “balance“, “status” and “employee”.

### Module for the Admin Login

```
def AdminLogin():
message = "Enter Username and Password"
title = "Admin Login"
fieldnames = ["Username", "Password"]
field = []
field = multpasswordbox(message, title, fieldnames)
if field[0] == 'admin' and field[1] == 'admin':
tkinter.messagebox.showinfo("Admin Login", "Login Successfully")
adminwindow()
else:
tk.showerror("Error info", "Incorrect username or password")
```
In the code above, which is for the admin login design window screen. The display screen have a level of username and password, and for the buttons have only two cancel and ok.

Then the title which is Admin Login, If the username and password is correct the popup message will appear login successfully while if it is wrong the popup message will appear incorrect username or password.(Leave Management System Project in Python)

You can also minimize or maximize the design of main screen window as in line with your choice and make it extra attractive.

When the above code is executed, let’s see the output of this code.

<img width="451" height="190" alt="image" src="https://github.com/user-attachments/assets/ee6e2f7c-2094-48e7-ab2e-7d9321128e42" />

### Module for the Employee Login

```
def EmployeeLogin():
message = "Enter Employee ID and Password"
title = "Employee Login"
fieldnames = ["Employee ID", "Password"]
field = []
field = multpasswordbox(message, title, fieldnames)

for row in conn.execute('SELECT * FROM employee'):
if field[0] == row[0] and field[1] == row[3]:
global login
login = field[0]
f = 1
print("Success")
tkinter.messagebox.showinfo("Employee Login", "Login Successfully")
EmployeeLoginWindow()
break
if not f:
print("Invalid")
tk.showerror("Error info", "Incorrect employee id or password")
```

```
In the code above, which is for the employee login design window screen. The display screen have a level of employee id and password, and for the buttons have only two cancel and ok.

Then the title which is Employee Login, If the employee id and password is correct the popup message will appear login successfully while if it is wrong the popup message will appear incorrect employee id or password.(Leave Management System Project in Python)

You can also minimize or maximize the design of main screen window as in line with your choice and make it extra attractive.
When the above code is executed, let’s see the output of this code.
```
<img width="464" height="190" alt="image" src="https://github.com/user-attachments/assets/c1f44bd9-76ef-40ea-99fa-4294dcbb5bbe" />

### Module for the Employee Registration

```
def registration():
message = "Enter Details of Employee"
title = "Registration"
fieldNames = ["Employee ID", "Name", "Contact Number", "Password"]
fieldValues = []
fieldValues = multpasswordbox(message, title, fieldNames)
while 1:
if fieldValues == None: break
errmsg = ""
for i in range(len(fieldNames)):
if fieldValues[i].strip() == "":
errmsg = errmsg + ('"%s" is a required field.\n\n' % fieldNames[i])

if errmsg == "": break
```
In the code above, which is for the employee registration design window screen. The display screen have a level of employee id, name, contact number and password, and for the buttons have only two cancel and ok.

You can also minimize or maximize the design of main screen window as in line with your choice and make it extra attractive.
When the above code is executed, let’s see the output of this code.

<img width="487" height="246" alt="image" src="https://github.com/user-attachments/assets/4ee7b4d0-e565-48ec-b4e2-3e00711e74a5" />

### Module for the Design Main Screen Window

```
root = Tk()
root.wm_attributes('-fullscreen', '1')
root.title("Leave Management System")
root.iconbitmap(default='leavelogo.ico')
filename = PhotoImage(file="background.gif")
background_label = Label(root, image=filename)
background_label.place(x=0, y=0, relwidth=1, relheight=1)
BtnFont = Font(family='Calibri(Body)', size=20)
MainLabel = Label(root, text="Leave Management System", bd=12, relief=GROOVE, fg="White", bg="blue",
font=("Calibri", 36, "bold"), pady=3)
MainLabel.pack(fill=X)
im = PhotoImage(file='login.gif')

AdminLgnBtn = Button(root, text='Admin login', bd=12, relief=GROOVE, fg="blue", bg="#ffffb3",
font=("Calibri", 36, "bold"), pady=3, command=AdminLogin)
AdminLgnBtn['font'] = BtnFont
AdminLgnBtn.pack(fill=X)


LoginBtn = Button(root, text='Employee login', bd=12, relief=GROOVE, fg="blue", bg="#ffffb3",
font=("Calibri", 36, "bold"), pady=3, command=EmployeeLogin)
LoginBtn['font'] = BtnFont
LoginBtn.pack(fill=X)


EmployeeRegistration = Button(root, text='Employee registration', command=registration, bd=12, relief=GROOVE, fg="blue", bg="#ffffb3",
font=("Calibri", 36, "bold"), pady=3)
EmployeeRegistration['font'] = BtnFont
EmployeeRegistration.pack(fill=X)

ExitBtn = Button(root, text='Exit', command=root.destroy, bd=12, relief=GROOVE, fg="red", bg="#ffffb3",
font=("Calibri", 36, "bold"), pady=3)
ExitBtn['font'] = BtnFont
ExitBtn.pack(fill=X)
```
In the code above , which is first of all you have to design the main screen window. This display screen have a buttons of admin login, employee login, employee registration and exit. 
Then the background image and the title.(Leave Management System Project in Python)

When the above code is executed, let’s see the output of this code.

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/a287d9c5-e819-4624-9dc5-8eb3b2bf6734" />

### 📌 Here's the full documentation for the [Leave Management System Project in Python](https://itsourcecode.com/free-projects/python-projects/leave-management-system-project-in-python-with-source-code/)

### Related Articles

* **[Leave Management System in PHP](https://itsourcecode.com/free-projects/php-project/leave-management-system-php-source-code/)**
* **[Leave Management System in C#](https://itsourcecode.com/free-projects/csharp/leave-management-system-in-c-with-source-code/)**
* **[Leave Management System Project in Laravel with Source Code](https://itsourcecode.com/free-projects/laravel/leave-management-system-project-in-laravel-with-source-code/)**
* **[Leave Management System Project in Node JS with Source Code](https://itsourcecode.com/nodejs-projects/leave-management-system-project-in-node-js-with-source-code/)**
* **[Leave Management System in C++ with Source Code](https://itsourcecode.com/free-projects/cplusplus-projects/leave-management-system-in-c-with-source-code-2/)**
  

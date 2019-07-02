# Usability Testing 

### 1.  What are the identified roles in the system?

Ans: The roles identified in the system are student, instructor, and admin.  
#### Student:
* Should be able to view the registered courses.
* Should be able to view the codeword for a particular course by clicking 'view codeword' button.
#### Instructor:
* Should be able to create the courses and codeword sets.
* Should be able to add or remove students for a particular course at any time.
#### Admin:
* Should be able to accept or reject instructor requests.
* Should be able to provide instructor privileges to the student who is acting as an instructor also. 

##### What are the tasks that need to be tested? What is the role (or roles) that are associated with each task?
             
We need to do testing in phases like:  

* Test the Functionality of the student: When a student tries to login with his/her credentials, a unique code word must generate and he/she should be able to see only his code word. 
* Test the Functionality of a instructor: In this role instructor should be able to add and delete the students. She/he should not be able to see the codeword that is generated to the student but generates the codeword.
* Test the functionality of an admin: In this role they should have the total access of the application.
* Test the functionality of all buttons(add, delete, cancel).  
* Test the functionality of Gmail verification: Gmail that is entered by anyone must be unique. 
* Need to test the overall functionality of a page. 
 ##### What is the role (or roles) that are associated with each task? For the tasks, put yourself in the position of the user.  What are you (as a user) trying to accomplish?  Separate individual tasks.  For example, a student registering for a class (and receiving their codeword) is a different task than a student retrieving their codeword for a class they've already registered for.
|  Sl.No  |              Test cases                                       |   Roles      |             
| ------- |-------------------------------------------------------------------| -------------| 
|**1.**  |  Sign up  |  Student,Instructor|                                                               
|**2.**  |  Login    | Student,Instructor,Admin        |  
|**3.**  | Forget Password | Student,Instructor    |
|**4.**  |  Logout   |  Student,Instructor,Admin     |
|**5.**  |View the code words to particular course| Student|
|**6.**  |Create a new course| Instructor|
|**7.**  |Remove a  course| Instructor|
|**8.**  | Add Student to  particular course |Instructor|
|**9.** | Remove Student to  particular course |Instructor|
|**10.** |Admin  accept instructor request|Admin|
|**11.** |Admin  reject instructor request|Admin|
|**12.** |Admin delete existing instructor account|Admin|
 * The first task is input validation which is considered to be somewhat easy and the roles associated with this task are student, teacher and admin.
 * The second task is creation of a class which is done by the teacher and this is considered as the easy task.
 * The next task is student registering for a course which involves student and teacher and the complexity of task is considered as medium.
 * The next task is generating unique codewords for students which is considered as somewhat hard and the role associated with this is teacher as he/she is the one who generates codewords.
 * The next task is receiving codeword by the student and this task is considered as easy.

##### For each task, define success and failure in testing the prototype. This goes beyond just the functionality working in the prototype; you've been asked by the client to consider things like signifiers, hints and ability to complete a task without instructions.

* In every phase we need to check the code generation to be unique. Most of the cases it can be failure. We need to focus more on the generation of codewords.
* E-mail verification should be done and there should be unique email when you register.
* It has a good logout signifier Which shows to logout.
* It has good hint to enter the email and password. If you’re the instructor, you can Check in the Checkbox provided so that you will register as an instructor. 
* Students can see the course names on the top.
* It has given hints like if you entered an existing email that you already registered, show that the user already registered.
* If user enter wrong credentials, it should show a message "Invalid username or password" which is considered as a good hint.
* Instructor can choose codeword as their need.
* We can able to add Instructor to add classes and students in course.
* We can add the courses .
* We can able generate the large set of code words.



 





















# Usability Testing 

#### 1.  What are the identified roles in the system?

Ans: The roles identified in the system are student, instructor, and admin.  
#### Student:
* Should be able to view the registered courses.
* Should be able to view the codeword for a particular course by clicking 'view codeword' button.
#### Instructor:
* should be able to view all the courses.
* Should be able to create the courses and codeword sets.
* Should be able to add or remove students for a particular course at any time.
#### Admin:
* Should be able to accept or reject instructor requests.
* Should be able to provide instructor privileges to the student who is acting as an instructor also. 

#### 2. What are the tasks that need to be tested? What is the role (or roles) that are associated with each task?
                                                       

|  Sl.No  |              Test cases                                       |   Roles      |             
| ------- |-------------------------------------------------------------------| -------------| 
|**1.**  |  Sign up  |  Student,Instructor|                                                               
|**2.**  |  Login    | Student,Instructor,Admin        |  
|**3.**  | Forget Password | Student,Instructor    |
|**4.**  |  Logout   |  Student,Instructor,Admin     |
|**5.**  |View the codeword of particular course| Student|
|**6.**  |Create a new course| Instructor|
|**7.**  |Remove a  course| Instructor|
|**8.**  | Add Student to particular course |Instructor|
|**9.** | Remove Student from particular course |Instructor|
|**10.** | Add a codeword set |Instructor, Admin|
|**11.** |Accepting instructor request|Admin|
|**12.** |Rejecting instructor request|Admin|
|**13.** |Deleting existing instructor account|Admin|
|**14.** |Add other admins|Admin|

#### 3. For each task, define success and failure in testing the prototype.

#### Success:
* If the students and instructors did sign up without any issues.
* If the users (students, instructors, and admin) log in successfully without facing any difficulties.
* If the students are able to view the unique codeword.
* If the instructors are able to add or remove students from a particular course.
* If the instructors are able to create a course.
* If the instructors and admin are able to create a codeword set.
* If the admin is able to accept or reject instructor request.
* If the admin is able to remove instructor or delete inactive accounts.
* If our user interface works on any screen irrespective of its size.

#### Failure:
* If we allow student or instructor to give email id while sign up which is already in use.
* If two or more students in the class get the same codeword.
* If the admin or instructor is able to view the codeword of the student.
* If our user design doesn't work well in different screen sizes.
* If the student is not able to view codeword for a particular course.




 





















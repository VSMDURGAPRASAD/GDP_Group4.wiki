## Use Cases
Use cases are identifying roles and different tasks that each role can do for achieving a goal. Use cases are important because we can know all the interactions between the users and systems.

### Use Case - 1  

**Title(Goal)**: Signup(User must Register with credentials to login into the system)    
**Primary Actors**: Students   
**Scope**: System    
**Level**: User Goals

**Story**: User must sign up to access this functionality. User must enter a username which is an email address and if it is a valid email address, then it stores to a database. If it is not a valid email address, then a warning message will be displayed as” Enter a valid email address. After entering a valid email address, the next step is that the user must enter a password and if it satisfies the rules, then it stores in a database. If the password is not valid then it will display a warning message as” Enter a valid password”. Confirmation of the password should be done. If you enter both passwords as same then it will create a password. If the login is successful, then it will direct to next page.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/StudentSignup.JPG)

### Use Case - 2 

**Title(Goal):**   This use case shows how an admin can add or delete or edit the codewords.      
**Primary Actor:** Admin   
**Level:** Admin   
**Scope:** System  
**Story:** Administrator of the site can make the codeword and erase the codeword and edit the codeword.  
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/AddorDelete.JPG)  

### Use Case - 3  

**Title:** Login(This use case shows the outline of how a user can login into the System)      
**Primary Actor:** Admin  
**Scope:** System  
**Story:** Every user enters the login credentials.After entering Login credentials, validation is done for the credentials entered.If the validation succeeds, then the user allowed to enter the home page.If the validation fails, then the user allowed to enter the credentials again.If the user forgot the password, there a forgot password option then the user can set a new password.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/loginusecase.jpeg)

### Use Case - 4

**Title(Goal):** Providing privileges to an instructor   
**Primary Actor:** Instructor  
**Scope:** System  
**Level:** User Goals   
**Story:** The instructor is provided the usernames of the students who have registered in their course. The instructor can create a class for registered students. By having these usernames, an instructor can perform CRUD operations on students or classes.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Privilege%20to%20instructor.PNG)  

### Use Case - 5   

**Title(Goal):** Students receiving codeword   
**Primary Actor:** Student  
**Scope:** System      
**Level:** User Goal  
**Story:** Every student must get a codeword in order to take a survey at the beginning and end of the course. By logging in, a student can find a "Get my codeword" button in which they can get their codeword by clicking on that button. A student can only be able to see that button at the beginning of the course and once the codeword is generated, the button should be disabled. 

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/codeword.PNG) 

### Use Case - 6   

**Title(Goal):** Logout   
**Primary Actor:** Student or Instructor or Admin      
**Scope:** System          
**Level:** Primary    
**Story:** Every user who had logged in should log out when they complete their work. When the user clicks on the logout button, if the logout is successfully done then they should get a message that "You are logged out successfully" and then return to the login page.
   
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/logout.PNG)   

### Use Case - 7  

**Title(Goal):** This use case shows the outline of how an Admin can remove the invalid accounts in a system.       
**Primary Actor:** Admin        
**Scope:** System            
**Level:** Primary    
**Story:** Admin will remove the invalid and inactive accounts from a database. So that only active accounts are available in the system.  
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/InavalidAccounts.jpeg) 

### Use Case - 8

**Title(Goal):** Student Login         
**Primary Actor:** Student                  
**Scope:** System         
**Level:** User Goals         
**Story:** The student can log in to the system using their registered email and password. The student can see his/her registered courses and also the corresponding codewords. The student can copy the codewords if needed. The student can be able to log out.         

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/student.png)  

### Use Case - 9  

**Title(Goal):** Remove the student from the course           
**Primary Actor:** Instructor         
**Level:** User Goal           
**Scope:** System           
**Story:** Instructor has to log in with his/her credentials. After authentication, 
the instructor can get directed to the home page in which he can find the courses tab.
By selecting a particular course tab, you can find student tab in which you can find all the students registered for that course. By clicking the delete button on a particular student email id from that student's tab, the instructor can remove the student from that course.         

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/removestudent.PNG)  

### Use Case - 10 

**Title(Goal):** Instructor to Add/Delete Course          
**Primary Actor:** Instructor         
**Level:** User Goal      
**Scope:** System     
**Story:** Instructor has to login with his/her credentials. Then the instructor will be directed to the home page where you will find an add Course button and delete Course Button. If you click on add Course then you can enter the Subject name, then you need to confirm the message, your Course will add. If you click on delete Course then you can enter the Subject name, then you need to confirm the message, your Course will delete.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/course.jpg)  

### Use Case - 11

**Title(Goal):** Forgot password    
**Primary Actor:** Student, instructor, admin   
**Level:** User Goal    
**Story:** Forgot password option will be available in the login page. When a user clicks on forgot password button, they will be asked to enter their username which is an email id. Then a link will be sent to the user email account to enter a new password. The user will now be able to log in with the email id and the new password.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/forgotpassword.PNG)

### Use Case -12

**Title(Goal):** Instructor SignUp          
**Primary Actor:** Instructor         
**Level:** User Goal      
**Scope:** System       
**Story**: User must sign up to access this functionality. User must enter a username which is an email address and if it is a valid email address, then it stores to a database. If it is not a valid email address, then a warning message will be displayed as” Enter a valid email address". After entering a valid email address, the next step is that the user must fill the fields to enter the password, confirm the password and check in the instructor check box. If both password and confirm password fields match, then the user account will be created and the credentials are stored in a database. If the passwords fields don't match, then it will display a warning message as” Enter password and confirm password fields are not matched”.If the login is successful, then it will direct to next page.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Instructor.JPG)  

### Use Case -13

**Title(Goal):** Backup Database          
**Primary Actor:** Admin, Instructor, and Student         
**Level:** User Goal      
**Scope:** System       
**Story:** Maintaining a database is must and it help's in persisting the data and it is equally important to maintain another database as a duplicate of the original to ensure the data is safe even when there is a serious data loss.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/database.png)


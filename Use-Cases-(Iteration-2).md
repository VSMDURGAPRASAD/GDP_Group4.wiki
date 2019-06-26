## Use Cases
Use cases are identifying roles and different tasks that each role can do for achieving a goal. Use cases are important because we can know all the interactions between the users and systems.

### Use Case - 1  

**Title(Goal)**: Student signup    
**Primary Actors**: Students   
**Scope**: System    
**Level**: User Goals

**Story**: Student must sign up to access this functionality. A student must fill an enter an Email Id, password and confirm password fields. Validation will be done and if it is a success, then the account will be created successfully. If it is a failure, then the student will be redirected to enter the username field and the process continues.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/studentsignup.PNG)


### Use Case - 2 

**Title(Goal):**   This use case shows how an admin can add or delete  the codewords.      
**Primary Actor:** Admin   
**Level:** Admin   
**Scope:** System  
**Story:** Administrator of the site can add the  codeword and delete the codeword.  
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/2usecase.JPG)  

### Use Case - 3  

**Title:** User login           
**Primary Actors:** Admin, Instructor, Student.              
**Scope:** System                
**Story:** Every user must enter the login credentials in order to enter to their respective home pages(FR 2.1,2.2,2.3). After entering login credentials, validation is done for the credentials entered. If the validation succeeds, then the user is allowed to enter the home page. If the validation fails, then the user is redirected to enter the credentials again(FR 2.4,2.5,2.6). The system will show the password only when the user requested to see it(FR 2.8 )

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Log%20in%20use%20case.png)



### Use Case - 4

**Title(Goal):** Instructor tasks   
**Primary Actor:** Instructor  
**Scope:** System  
**Level:** User Goals   
**Story:** The instructor is provided the usernames of the students who have registered in their course. The instructor can create a class for registered students. By having these usernames, an instructor can perform CRUD operations on students or classes.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Instructortasks.png)  

### Use Case - 5   

**Title(Goal):** Students receiving codeword               
**Primary Actor:** Student                 
**Scope:** System                       
**Level:** User Goal                      
**Story:** Every student must get a codeword in order to take a survey at the beginning and end of the course. By logging in, a student can find a "view codeword" button in which they can get their codeword by clicking on that button. A student can only be able to see that button at the beginning of the course and once the codeword is generated, the button should be disabled and the codeword will be displayed in that place. 

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/UseCase5.jpeg) 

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

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Inactiveaccounts.JPG) 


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
**Story:** Forgot password option will be available in the login page. When a user clicks on the forgot password button, they will be asked to enter their Email Id. Then a link will be sent to the user email account to enter a new password. The user will now be able to log in with the email id and the new password.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/forgot%20password.png)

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

### Use Case - 14 

**Title(Goal)**: Instructor signup    
**Primary Actors**: Instructors   
**Scope**: System    
**Level**: User Goals

**Story**: Instructor must sign up to access this functionality. An instructor must fill an enter an Email Id, password and confirm password fields. Verification of the entered details will be done by an admin and if it is a success, then the account will be created successfully. If it is a failure, then the instructor will be redirected to enter an Email Id field and the process continues.

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Instructorsignup.PNG)
 ### Use Case -15  
**Title(Goal):** Instructor Privileges         
**Primary Actor:** Admin, Instructor         
**Level:** User Goal      
**Scope:** Organisation  
**Story:** User logins the page and navigates to the home page and selects from the list .There is a accept button or   decline button in the list. If the user clicks the accept button then system will update the user roles as an instructor   privileges .If the user clicks on the decline button ,then system will redirects back to the home page .     
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/15%20Usecase.JPG)    




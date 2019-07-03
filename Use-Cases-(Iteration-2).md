## Use Cases
Use cases are identifying roles and different tasks that each role can do for achieving a goal. Use cases are important because we can know all the interactions between the users and systems.

### Use Case - 1
**Title(Goal)**: Student signup    
**Primary Actors**: Students   
**Scope**: System    
**Level**: User Goals     
**Story**: Student must sign up to access this functionality (FR 1.1). A student must fill an enter an Email Id, password and confirm password fields (FR 1.4). Validation will be done and if it is a success, then the account will be created successfully (FR 1.10). If it is a failure, then the student will be redirected to enter the username field and the process continues(FR 1.4).

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/studentsignup.PNG)

### Use Case - 2
**Title(Goal)**: Instructor signup    
**Primary Actors**: Instructors   
**Scope**: System    
**Level**: User Goals    
**Story**: Instructor must sign up to access this functionality (FR 1.2). An instructor must fill an enter an Email Id, password and confirm password fields (FR 1.5). Verification of the entered details will be done by an admin (FR 3.1) and if it is a success, then the account will be created successfully (FR 1.11). If it is a failure, then the instructor will be redirected to enter an Email Id field and the process continues (FR 1.5).

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Instructorsignup.PNG)  

### Use Case - 3
**Title:** User login           
**Primary Actors:** Admin, Instructor, Student.              
**Scope:** System         
**Level**: User Goals                  
**Story:** Every user must enter the login credentials in order to enter to their respective home pages(FR 2.1,2.2,2.3). After entering login credentials, validation is done for the credentials entered (FR 1.4). If the validation succeeds, then the user is allowed to enter the home page (FR 2.5). If the validation fails, then the user is redirected to enter the credentials again(FR 2.4,2.5,2.6). The system will show the password only when the user requested to see it(FR 2.8 )

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Log%20in%20use%20case.png)


### Use Case - 4
**Title(Goal):** Forgot password    
**Primary Actor:** Student, instructor, admin   
**Level:** User Goal    
**Story:** Forgot password option will be available in the login page (FR 2.7). When a user clicks on the forgot password button, they will be asked to enter their Email Id(FR 2.9). Then a link will be sent to the user email account to enter a new password(FR 2.8). The user will now be able to log in with the email id and the new password (FR 2.1, 2.2, 2.3).

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/forgot%20password.png)



### Use Case - 5
**Title(Goal):** Students receiving codeword               
**Primary Actor:** Student                 
**Scope:** System                       
**Level:** User Goal                      
**Story:** By logging in, a student can find a "view codeword" button in which they can get their codeword by clicking on that button (FR 5.4). A student can only be able to see that button at the beginning of the course and once the codeword is generated, the button should be disabled and the codeword will be displayed in that place (FR 5.5). 

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/UseCase5.jpeg) 


### Use Case - 6
**Title(Goal):** Add Course          
**Primary Actor:** Instructor         
**Level:** User Goal      
**Scope:** System     
**Story:** Instructor has to login with his/her credentials(FR 2.2). Then the instructor will be directed to the home page (FR 2.5),if you  click on add course (FR 4.1), then it will direct to page that has course name, code word set name, initial survey,starting survey and then submit(FR 4.1).  

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/addingcourse.JPG)


### Use Case - 7
**Title(Goal):** Instructor to Delete Course          
**Primary Actor:** Instructor         
**Level:** User Goal      
**Scope:** System     
**Story:** Instructor has to login with his/her credentials(FR 2.2). Then the instructor will be directed to the home page where you will find an Courses button(FR 2.5). If you click on Courses then you will direct to a page that has courses tab and actions tab,then in actions we have edit and delete buttons if you click on delete then you need to confirm the delete, your Course will delete(FR 4.2).Then it will redirect to the home page.
 ![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/deletecourse.JPG)


### Use case - 8
**Title(Goal):** Add a student to a particular course   
**Primary Actor:** Instructor  
**Level:** User Goal    
**Story:** Instructor has to log in with his/ her credentials(FR 2.2). After authentication, the instructor homepage will be displayed(FR 2.5). Click on courses button to view the list of courses(FR 4.7). Then click on a specific course in which the instructor wants to add student(FR 4.2). By clicking the specific course button, you will be able to see the list of students having 'Add' button beside them. By clicking on the 'Add' button, the instructor can add that student to the selected course(FR 4.3).   
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/addparticularstudent.PNG) 



### Use Case - 9
**Title(Goal):** Delete a student from a particular course           
**Primary Actor:** Instructor         
**Level:** User Goal           
**Scope:** System           
**Story:** Instructor has to log in with his/her credentials(FR 2.2). After authentication, the instructor homepage will be displayed(FR 2.5). Click on courses button to view the list of courses(FR 4.7). Then click on a specific course in which the instructor wants to delete student(FR 4.4). By clicking the specific course button, you will be able to see the list of students having 'Delete' button beside them. By clicking on the 'Delete' button, the instructor can delete that student from the selected course(FR 4.4). 

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/deleteparticularstudent.PNG)  


### Use case - 10
**Title(Goal):** Add a codeword to codeword set      
**Primary Actor:** Instructor            
**Level:** User Goal                 
**Scope:** System                   
**Story:** Instructor has to login with his/her credentials(FR 2.2). Then the instructor will be directed to the home page if the instructor clicks on codeword(FR 2.5), then it will direct to page that has a list of allotted codeword set names, click on the specific codeword set name and click add codeword. Enter codeword and confirm to add, then the codeword will be added (FR 4.11).              
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/addcodeword.PNG)



### Use case - 11
**Title(Goal):** Delete a codeword from codeword set           
**Primary Actor:** Instructor          
**Level:** User Goal              
**Scope:** System            
**Story:** Instructor has to login with his/her credentials(FR 2.2). Then the instructor will be directed to the home page if the instructor clicks on codeword(FR 2.5), then it will direct to page that has a list of allotted codeword set names(FR 2.5), click on the specific codeword set name and click delete then the codeword will be deleted (FR 4.12).              
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/usecase11.jpeg)


### Use Case - 12  
**Title(Goal):** Add instructor        
**Primary Actor:** Admin         
**Level:** User Goal      
**Scope:** System  
**Story:** Admin has to log in with his/her credentials(FR 2.2). After authentication, the home page will be displayed(FR 2.5). By clicking on the 'Add instructor' button, admin can find the list of requests that are sent by the users during signup(FR 3.3). From that list, by clicking on the 'Add' button beside the Email Id, the admin can add instructor(FR 5.6).   

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Add%20instructor.jpeg)


### Use Case - 13  
**Title(Goal):** Delete instructor        
**Primary Actor:** Admin         
**Level:** User Goal      
**Scope:** System  
**Story:** Admin has to log in with his/her credentials(FR 2.3). After authentication, the home page will be displayed(FR 2.5). By clicking on the 'Delete instructor' button, admin can find the list of instructors. From that list, by clicking on the 'Delete' button beside the Email Id, the admin can delete instructor (FR 3.5).   
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/UseCase17.jpeg)  


### Use Case - 14  
**Title(Goal):** Add codeword set        
**Primary Actor:** Admin         
**Level:** User Goal      
**Scope:** System  
**Story:** Admin has to log in with his/her credentials(FR 2.3). After authentication, the home page will be displayed(FR 2.5). By clicking on the 'Add' button beside codeword set, the admin will be directed to enter codeword set name and by clicking on 'Add' button, the codeword set is added (FR 3.1).
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/cosewordset.jpeg)

### Use Case - 15
**Title(Goal):** Delete codeword set   
**Primary Actor:** Admin   
**Level:** User Goal  
**Scope:** System  
**Story:** Admin has to log in with his/her credentials(FR 2.3). After authentication, the home page will be displayed(FR 2.5). By clicking on the 'Delete' button beside codeword set, the admin will be directed to enter codeword set name and by clicking on 'Delete' button, the codeword set is deleted(FR 3.2).
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/codewordsetdelete.jpeg) 

### Use Case - 16                
**Title(Goal):** This use case shows the outline of how an Admin can remove the invalid accounts in a system.                  
**Primary Actor:** Admin               
**Scope:** System                           
**Level:** Primary                        
**Story:** Admin will remove the invalid and inactive accounts from a database(FR 3.4). So that only active accounts are available in the system.                      

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/Inactiveaccounts.JPG) 


### Use Case - 17
**Title(Goal):** Logout   
**Primary Actor:** Student or Instructor or Admin      
**Scope:** System          
**Level:** Primary    
**Story:** Every user who had logged in should log out when they complete their work(5.8,4.13,3.6). When the user clicks on the logout button, if the logout is successfully done then they should get a message that "You are logged out successfully" and then return to the login page.
   
![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/logout.PNG)   



### Use Case -18
**Title(Goal):** Backup Database          
**Primary Actor:** Admin, Instructor, and Student         
**Level:** User Goal      
**Scope:** System       
**Story:** Maintaining a database is must and it help's in persisting the data and it is equally important to maintain another database as a duplicate of the original to ensure the data is safe even when there is a serious data loss(FR 7.1).  

![](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Usecase%20Diagrams/database.png)

### Use Case -19
**Title(Goal):** Student home page          
**Primary Actor:** Student         
**Level:** User Goal      
**Scope:** System       
**Story:** Student can see his/her current enrolled courses and previously enrolled courses or completed courses if any(FR 5.2, 5.3).

### Use Case -20
**Title(Goal):** Student survey         
**Primary Actor:** Student         
**Level:** User Goal      
**Scope:** System       
**Story:** Student can see his/her current enrolled course surveys when posted by instructor and ready(FR 5.7).

### Use Case -21
**Title(Goal):** Codeword rules and regulations         
**Primary Actor:** Admin, and Instructor         
**Level:** User Goal      
**Scope:** System       
**Story:** Code words are not repetitive and should not be the same. They should not consist of a combination of both lower case and upper case letters(FR 6.1, 6.2).  

### Use Case -22
**Title(Goal):** Admin add another Admin           
**Primary Actor:** Admin          
**Level:** User Goal      
**Scope:** System       
**Story:** An admin can add another admin.     




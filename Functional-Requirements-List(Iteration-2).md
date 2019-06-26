##### Functional Requirements List 
A  functional requirement defines a function of a system or its component. Functional requirements specify particular results of a system or component.

|  Sl.No  |                   Requirement                                     |      Use Case        |      Priority       |
| ------- |-------------------------------------------------------------------| ---------------------|-------------------| 
|**1.**   |**Sign up functional requirements for users**                      |                      |                   |
|  1.1    |The system SHALL allow the students to sign up.                    |           1          |          1        |
|  1.2    |The system SHALL accept the login credentials of students.         |           3          |          2        |
|  1.3    |The system SHALL allow users to type password more than 5 characters.|                    |           1       |
|  1.4    |The system SHALL store the credentials to the database.            |          1           |          4        |
|  1.5    |The system SHALL hide the password when it is typed.              |                      |                   |
|  1.6    |The system SHAll use encryption techniques to store the password in the database.|         |                 |
|  1.7    |The system SHALL send the verification link to the email address which is provided while sign up.             |                   
|  1.8    |The system SHALL NOT allow duplicate email signups which are already used to signup.|       |                 |   
|**2.**   |**Login functional requirements for Member**                       |                      |                   | 
| 2.1     |The system SHALL allow the student to log in.                  |              3        |                   | 
| 2.2     |The system SHALL allow the instructor to login.                    |     3                |                   |
| 2.3     |The system SHALL allow the admin to login.                         |   3                 |                   |
| 2.4     |The system SHALL validate the credentials using the credentials stored in the database. |3
| 2.5     |The system SHALL redirect to the respective homepage based on the user.|      3            |                  |  
| 2.6     |The system SHALL show an error message if the user entered invalid credentials.|   3       |                  |
| 2.7     |The system SHALL provide forgot password option to set a new password.   |   11              |                |
| 2.8     |The system SHALL show the password only when the user requested to see the password.|  3    |                 |
|**3.**  |**Admin functional requirements**                                  |                      |                   |  
|  3.1   |The system SHALL  allow admin to sign up.                   |     3   |        1           |  
|  3.2   |The system SHALL allow admin to add/delete the codeword set. |  14   |           2          |                   |  
|  3.3   |The system SHALL NOT allow admin to accept the users who fail to verify their email. |     |    2     |    |   
|  3.4   |The system SHALL allow admin to give instructor privileges to those requested for access.|    15   |  1    |  |   
|  3.6   |The system SHALL allow the admin to delete inactive users.    |   16     |    2    |        |   
|  3.7   |The system SHALL NOT allow admin to create classes.|        |        |
|  3.8   |The system SHALL allow admin to see the code word sets.|        |        |
|  3.9   |The system SHALL allow the admin to log out successfully.           |   17      |    1   |        |     
|**4.**   |**Instructor functional requirements**   
|  4.1    | The system SHALL allow the instructor to add a course in the dashboard.|   6  |              |     
|  4.2    | The system SHALL allow the instructor to delete a course in the dashboard.|   7              | 
|  4.3    | The system SHALL NOT allow the instructor to view code words of the Students.
|  4.4    | The system SHOULD check whether the code word is the minimum of 5 characters.
|  4.5    | The system SHALL allow the instructor to add the students.|            4   |             8 |
|  4.6    | The system SHALL allow the instructor to delete the students.
|  4.7    | The system SHALL allow the instructor to create a code Word set.       |                 |                   |
|  4.8    | The system SHALL allow the course duration default to four months from the current date. |                   |
|  4.9    | The system SHALL allow the instructor to give the course name while course creation.     |                   |   
|  4.10   | The system SHALL allow the instructor to view the courses.|   | 
|  4.11   | The system SHALL allow viewing the percentage of students who have received codewords.|    |
|  4.12   | The system SHALL allow viewing enrolled students.|    |
|  4.13   | The system SHALL allow the instructor to give a list of students through CSV file.
|  4.14   | The system SHALL allow the instructor to provide initial and final survey links for the course.
|  4.15   | The system SHALL allow the instructor to Logout upon instructor Request.|                |                   |
|**5.**   |**Student functional requirements**                                |                      |                    
|  5.1    |The system SHALL give feedback to the user about successful registration.|                |                   |
|  5.2    |The system SHALL show the students a list of enrolled courses. |                   |                  |
|  5.3    |The system SHALL allow the student to check previously enrolled course and their corresponding code word.     |
|  5.4    |The system SHALL allow the Student to get a codeword from the student dashboard.|             |              |
|  5.5    |The system SHALL send feedback to the instructor when they click on 'get the codeword' button  |             |   
|  5.6    |The system SHALL allow a user to apply for instructor privileges.|                     |                   |      
|  5.7    |The system SHALL allow the Student to take the corresponding surveys when available.|     |                   |   
|  5.8    |The system SHALL allow the Student to log out.  |                     |                   |   
|**6.**   |**Code word functional requirements**                              |                     |                   |
|  6.1    |The system SHALL NOT allow the codewords which are similar to each other.|                |                   |
|  6.2    |The system SHALL NOT allow the codewords which consist of a combination of both lower case and upper case letters.           |   
|**7.**   |**Additional functional requirements**                              |                    |                   |
|  7.1    |The system MAY display how strong the password is when the user entered it.|             |                   |                 
|  7.2    |The system MAY acknowledge to the student through email when he/she received a codeword.|                   |
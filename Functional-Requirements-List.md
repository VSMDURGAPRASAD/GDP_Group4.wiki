##### Functional Requirements List 
A  functional requirement defines a function of a system or its component. Functional requirements specify particular results of a system or component.

|  Sl.No  |                   Requirement                                     |      Use Case        |      Priority       |
| ------- |-------------------------------------------------------------------| ---------------------|-------------------| 
|**1.**   |**Sing up functional requirements for Member**                     |                      |                   |
|  1.1    |The system SHALL allow the users to sign up                        |           1          |          1        |
|  1.2    |The system SHALL accept the login credentials of students          |           3          |          2        |
|  1.3    |The system SHALL allow instructors to do CRUD operations on classes|           4, 10      |          5        |
|  1.4    |The system SHALL allow the instructors to do CRUD operations on students|     4, 9        |          5        |
|  1.5    |The system SHALL store the credentials to the database             |          1           |          4        |
|  1.6    |The system SHALL show '*' for the whole password                   |                      |                   |
|  1.7    |The system SHALL accept the login credentials of instructors       |                      |                   |
|  1.8    |The system SHALL send the verification link to the email address which is provided while sign up              |                   
|**2.**   |**Login functional requirements for Member**                       |                      |                   | 
| 2.1     |The system SHALL allow the student to login                        |                      |                   | 
| 2.2     |The system SHALL allow the Instructor to login                     |                      |                   |
| 2.3     |The system SHALL allow the Admin to login                          |                      |                   |
| 2.4     |The system SHALL allow a user to enter the credentials             |                      |                   |
| 2.5     |The system SHALL validate the credentials using the credentials stored in the database
| 2.6     |The system SHALL redirect to the respective homepage based on the user|                   |                   |  
| 2.7     |The system SHALL show an error message if the user entered invalid credentials|           |                   |
| 2.8     |The system SHALL provide forgot password option to set new password   |                   |                   |
|**3.**   |**Admin functional requirements**                                  |                      |                   |
|  3.1    |The System SHALL allow admin to login                             |                      |                   |  
|  3.2    |The System SHALL allow an Admin to Add the codeword                |                      |                   |
|  3.3    |The System SHALL allow an Admin to Delete the codeword            |                      |                   |
|  3.4    |The System SHALL allow the admin to Edit the codeword             |                      |                   |
|**4.**   |**Instructor functional requirements**   
|  4.1    | The System SHALL allow Instructor to register                    | 10                    |         1
|  4.2    | The System SHALL accept the Instructor credentials.               |  3                     |        2
|  4.3    | The System SHALL store the email Id in the database if it is valid|    1                  |      4          |
|  4.4    | The System SHALL store the password in the database if it is valid|     1                  |      4          |
|  4.5    | The System SHOULD Provide a link to reset the Password.           |     11                |  5              |
|  4.6    | The System SHALL allow storing credentials to the database.       |     12               |  5         |
|  4.7    | The System SHALL allow Instructor to add  Course in the dashboard. |       10             |   3  
|  4.8    | The System SHALL allow Instructor to delete  Course in the dashboard|  10                | 3
|  4.9    | The System SHALL Not allow Instructor to view Code words of the Students
|  4.10   | The System SHALL allow Instructor to view the email Id's of Students, Who has Registered in that Course.
|  4.11   | The System SHALL allow Instructor to add the Students.
|  4.12   | The System SHALL allow Instructor to delete the Students.
|  4.13   | The System SHALL allow Instructor to view the list of Students enrolled in the course    |                   |
|  4.14   | The System SHALL allow Instructor to Create a Code Word Set.       |                      |                   |
|  4.15   | The System SHOULD allow Instructor to delete a code word once it is used.
|  4.16   | The System SHALL allow Instructor to Logout upon Instructor Request.
|**5.**   |**Student functional requirements**                                |                      |                   |
|  5.1    |The system SHALL allow a student to register                       |                      |                   |
|  5.2    |The system SHALL store the email Id in the database.               |                      |                   |
|  5.3    |The system SHALL validate the email Id.                            |                      |                   |
|  5.4    |The system SHALL store the password in the database.               |                      |                   |
|  5.5    |The system SHALL validate the password.                            |                      |                   |
|  5.6    |The system SHALL NOT store the password in the database as plain text.|                   |                   |
|  5.7    |The system SHALL give feedback to the user about successful registration.|                |                   |
|  5.8    |The system SHALL allow the student to Sign In.                         |                  |                   |
|  5.9    |The system SHALL show the student a list of enrolled courses with corresponding cord word.|                   |                  |
|  5.10    |The system SHALL allow the student to check previously enrolled course and their corresponding code word.               |                      |                   |
|  5.11    |The system SHALL allow Student to log out.                         |                     |                   |  
| **6.**  |**Additional functional requirements**                             |                      |                   |    
|  6.1    |The system MAY perform responsively.                         |                  |                   |  
|  6.2    |The system SHALL work on iPhone 5S.                       |                  |                   |  
|  6.3    |The system SHOULD persist the data.                         |                  |                   |    
|  6.4    |The system Shall look very clearly                          |                  |                    |  
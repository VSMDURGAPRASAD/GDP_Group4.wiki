##### Functional Requirements List 
A  functional requirement defines a function of a system or its component. Functional requirements specify particular results of a system or component.

|  Sl.No  |                   Requirement                                     |      Use Case        |      Priority       |
| ------- |-------------------------------------------------------------------| ---------------------|-------------------| 
|**1.**   |**Funtional requirements for User Management**                 |                      |                   |
|  1.1    |The system SHALL allow the user to register successfully with email id, full name, and password                  |           1          |                  |
|  1.2    |The system SHALL send a verification email to the user while registration.                   |  2                   |                  |
|  1.3    |The system SHALL store the credentials into the database in an encrypted format|  1,2    |                 |
|  1.4    |The system SHALL NOT allow a user to register with already registered email |  1    |                 |   |
|  1.5    |The system SHALL prompt the user based on validation like errors|   2   |                 |   
|  1.6    |The system SHALL allow the user to sign in with the registered credentials.|    1,2       |                   
|  1.7    |The system SHALL NOT display the typed passwords       |          18          |                  |
|  1.8    |The system SHALL ask the user for correct credentials if they were wrong.|1      |                   |
|  1.9    |The system SHALL provide an option to reset the password.|2             |                   |
| 1.9.1|  The system SHALL send a link to the registered email for resetting the password| | |
| 1.9.2|  The system SHALL ask the user for the new password and update the database| | |
| 1.9.3|  The system SHALL help the user in setting up the password with instruction and level of password | | |
| 1.9.4|  The system SHALL direct the user to the respective dashboard based on the  roles after successful sign in| | |
| 1.9.5|  The system SHALL allow the to logout successfully when requested| | |
|**2.**   |**Login functional requirements for users**                       |                      |                   | 
| 2.1     |The system SHALL allow the student to log in.                  |              3      |                   | 
| 2.2     |The system SHALL allow the instructor to login.                    |     3            |                   |
| 2.3     |The system SHALL allow the admin to login.                         |   3              |                   |
| 2.4    |The system SHALL accept the login credentials of students.         |           3          |                  |
| 2.5    |The system SHALL accept the login credentials of instructors.       |           3          |                  |
| 2.6    |The system SHALL validate the credentials using the credentials stored in the database. |18
| 2.7     |The system SHALL redirect to the respective homepage based on the user.|      3            |                  |  
| 2.8     |The system SHALL show an error message if the user entered invalid credentials.|   3       |                  |
| 2.9     |The system SHALL provide forgot password option to set a new password.   | 4             |                |
| 2.10    |The system SHALL allow the user to enter Email Id when the user clicks on forgot password     |4        |
|**3.**  |**Admin functional requirements**                                  |                      |                   |
|  3.1   |The system SHALL allow admin to give instructor privileges to those requested for access.|  12     |      |  |     
|  3.2   |The system SHALL  allow admin to add the codeword set.                   |     14   |                  |  
|  3.3   |The system SHALL allow admin to delete the codeword set. | 15   |                     |  
|  3.4   |The system SHALL allow admin to edit codeword set      |  10,11    |      |            |          
|  3.5   |The system SHALL allow the admin to delete inactive users.    |16        |        |        |   
|  3.6   |The system SHALL allow admin to delete the instructor.   |   13      |            |
|3.7 |The system SHALL allow admin adding a code word to codeword set. |10|    |
|3.9 |The system SHALL allow the student to take the survey when available and directs them to a survey page. |11|    |  
|  3.10   |The system SHALL allow the student to request the instructor privileges using the “request for instructor access” button.|    22     |         |   
|  3.11   |The system SHALL send an acknowledgement email to the student after pressing the “request for instructor access” button.|    17    |       |  
| 3.12  |The system SHALL send a notification to admin when student presses “request for instructor access” button.| 17 ||
|**4.**   |**Instructor functional requirements**   |   |  |
|         |**Instructor Dashboard view**|  |  |
|   4.1      | The system SHALL allow the instructor to navigate to courses dashboard or code word set dashboard|   |   |   |
|   4.2      | The system SHALL display the instructor's "all,current and completed courses" in the courses dashboard|  |  |  
|    4.3     | The system SHALL display a display a detailed course name.|   6  |              |     
|   4.4  | The system SHALL display the ratio of students who had seen their allotted code words.|   7              | 
|  4.5   | The system SHALL display initial and final survey link or no link( if it's not available)of the course.|   8 |           |
|  4.6   | The system SHALL display the start date and end date of the course.|9| |
|  4.7   | The system SHALL be responsive on user dashboards in I Phone 6s      |   10              |
|    | **Course Management**      |   10              |                   
|  4.8    | The system SHALL provide an option to edit and delete the course .  | 6   | 
|  4.9   | The system SHALL allow the instructor to create a course using "add course".|6|  |  
|  4.10   | The system SHALL ask the instructor to provide the unique course(mandatory).|6|  | 
|  4.11   | The system MAY ask the instructor to provide the start and end dates, initial and final survey links,upload student list assign a codeword set(all of these are optional and can be updated later using edit option)|6|  |                 
|  4.12   | The system SHALL allow the instructor to manage the courses using edit option.| 6   | 
|  4.13   | The system SHALL allow instructor to update initial and final links for the survey,also change the start and end dates, update the codeword set and freeze it as well as adding students to the class| 5   |
|  4.14   | The system SHALL allow the instructor to add students to class either using name and mail id of each student one at a time or else a file upload containing the student details that are needed to be added.| 8   |   |
|**5.**   |**Student functional requirements**       |                           |                      |  
|  5.1    |The system SHALL show the student dashboard to the student after a successful login. |        19           |                  |
|  5.2    |The system SHALL allow the student to navigate to all, current, and completed courses.|19||
|  5.3    |The system SHALL display the student detailed course name, codeword reveal button, and links to the survey if they are available.|      5       |             |
|  5.4    |The system SHALL display the allotted codeword to the student when the codeword button is pressed.  |  5  |  
|  5.5    |The system SHALL vanish the codeword button once pressed and display the codeword.|        12             |                 |      
|  5.6    |The system SHALL send an acknowledgment to the Instructor when the codeword button is pressed.|20|  |   
|  5.7    |The system SHALL provide an option to copy the code word. |       17              |                   |   
|  5.8    |The system SHALL allow the student to take the survey when available and directs them to a survey page.| 17|                   |   
|  5.9    |The system SHALL allow the student to request the instructor privileges using the “request for instructor access” button.| 17|                   | 
|5.10|The system SHALL send an acknowledgment email to the student after pressing the “request for instructor access” button. |17|     |    
|  5.11|The system SHALL send an acknowledgment email to the student after pressing the “request for instructor access” button.| 17|      |     
|  5.12|The system SHALL send a notification to admin when student presses “request for instructor access” button.| 17| |
|**6.**   |**Codeword functional requirements**| |                   |
|  6.1    |The system SHALL NOT allow the codewords which are similar to each other.|       21       |                   |
|  6.2    |The system SHALL NOT allow the codewords which consist of a combination of both lower case and upper case letters.           | 21| |
|**7.**     | **Functional Requirements for Soft rules**|      |     | 
| 7.1 | The system SHALL consider a word as a violation of the soft rule if its length is 4.|  |  |
| 7.2 | The system SHALL consider two words are similar if they have at least 2 similar letters.|  | |
| 7.3 | The system SHALL consider a word as a violation of the soft rule if its length is 15.|  | |
|**8.**|  **Functional Requirements for Hard rules**|      |     | 
| 8.1|The system SHALL allow a minimum length of 3 letters and a maximum of 15 letters in a codeword set.| | |
| 8.2 |The system SHALL NOT allow spaces in the codewords.|  |  |
| 8.3 | The system SHALL NOT  allow the same codeword twice in a codeword set.|  |  |
| 8.4 | The system SHALL allow Codewords with length 5 and above are accepted.|  |   |
| 8.5 | The system SHALL NOT  allow digits in the codeword.|   |  |
| 8.6 | The system SHALL NOT allow special characters in a codeword.|   |   |
| 8.7 | The system SHALL NOT allow camelcase of words as a codeword.|   |  | 
|**9.**   |**Additional Functional Requirements**   |     |     |        |   
|  9.1  |The system SHALL allow persistent database maintainability |    18   |       |        | 

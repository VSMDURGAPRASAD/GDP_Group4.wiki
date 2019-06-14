## Client Meeting - 1:
**Date: 06/13/2019**

**Time: 10:20 AM**

**Attendees:** Mallikarjuna Bodepudi, 
Swathi Challagundla, 
Sneha Madhavaram, 
Vamshi Krishna Nuka, 
Sai Manikanta Durga Prasad Vinukonda, and
Dr. Charles Hoot Jr.

**Agenda**  
project kick off meeting

**Questions asked and answers provided:**

Q) What are the things that lead to failure in the previous project?     
A)  Teams are not consistent and they are not perfect in testing. Also there are some problems with the  things like reading stuff and issues with knowing codewords that are similar to each other.

Q) What are the rules of the codeword?  
*  They can't be too similar and if they sound similar, both the codewords won't be used.
*  They should be recognizable english letters.
*  They should be either all uppercase or all lower case.
   
  
Q) How the login functionality should be?    
A) Never use the SID's anywhere in the project.
*   Use something that is outside of the institution like gmail or something else.
*   The password should be reasonably strong.
*   It should have options like reset password and email verification
*   Don't store the password as the plaintext in the DB.   
*   Need to have somewhere distinguishing the roles whether they are student, teacher or admin. One option is to make a dropdown to select the role. 
  
Q) What are the rules for the creation of codeword and the length of the codeword set?         
 A) It is good if the codeword set is of length 200 and the codeword should have a minimum length of 5 letters.
*   The instructor should not know which codeword was picked by which student and codeword should be encrypted. 
*   Once the codeword is picked by the student, he should not be able to change the codeword.
*   The users who are logging in for the second time should not be able to get the button to click again for the codeword.
*   Give a warning if the number of students are very less in percent compared to the codeword set.
*   If the student accidentally provide a wrong email address, then burning of codeword should happen.
* If you delete a student, donot reuse the same codeword to the other student.  
    
Q) How the login page of the student should look like?      
A) The login page of the student should be as follows:  
*  It must contain the courses registered and a clickable button to pick a codeword. 
*  Dashboard should be clean and well readable.

Q)What should the instructor log in page contain?   
A) The login page of the instructor should be as follows:  
* The instructor should be able to create the course, class and generate different codewords.
* He/she should be able to add and remove students one or more at a time and should be able to know how many number of students in a course has picked the codeword.
* Provide required privileges to the account.

**Content of discussion**  
  The primary consideration of the mobile application is it must be responsive and must be  compatible with iPhone 5s. Email address and name should be paired up because codewords are received through the email and they can know the name of the student through that email address.   
 Things to be done by the end of this term:
*  Have an idea about prototypes which functions and which doesn't functions. 
*  Determining whether the existing document is ok or not.
*  Make sure your authentication services are good or not. 
*  Everything should be directly accessible in the application.   
*  The start and end dates need to be default.                                                                         

**Assigned tasks, action items, and due dates**     
Working on it 

**Meeting ending time:** **12:17 PM**




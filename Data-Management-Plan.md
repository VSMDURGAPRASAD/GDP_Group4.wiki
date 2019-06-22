## Data Management Plan  
### Summary of the data we need to store:
The data that is to be stored is related to the codewords, users, courses, and coursestudent. The list of the fields are as follows:  
Codewords : codewordset, codeword, is_sent.   
Users : email _id, password, fisrt_name, last_name, acc_created, last_seen, role.   
Courses : course_name, start_date, end_date, initial_survey, final_survey, course_created_date, codewordset_type.    
Coursestudent : email_id, course_name, codeword, is_displayed.
  
#### The information needed to be stored for signup 

User name   
Mail id  
Password(Encrypted Format)   
#### The information needed to be stored for login

Mail id  
Password  
We are using a No Sql to store the data .  
Below is the sample schema  

var **admin**= new Schema({  
**email:** { 
type:String,  
required:true,  
unique:true},    
**password:** {   
 type: String ,  
 required: [true, 'Password cannot be left blank']},  
});

var **studentdetailcourse**  = new Schema({  
**email_id:**{  
type:String,    
required:true,  
unique:true},  
**course_name:**{  
type: String,  
required:true,  
unique:true},    
**codeword :**{  
type:String,    
unique: true },    
**isAssigned :**{  
type: Boolean,    
required: true });      
var **codeword** = new Schema({  
 **codewordset:**{  
type: String,  
 required: true},          
});    

  

**Data Usage** 

1. When instructor,Students register with email,password they are stored in Admin table.

2. Students codewords are used for taking the Survey those codewords will Store in Student table.

3. Instructor information are stored in instructor table.The courses that need to be add/delete by instructor will be stored in Course table.

4. The email and percentage of codewords that student have recieved these are stored in  instructor table.

5. The Codeword set that are generate by instructor will be store in Codeword table.

6. In Course table Surveylinks that are done by students will be stored.

7. In Codeword table the Codeword that has been send by students will be stored.

8. In Student table the course names that students are registred will be stored.

**Initial plans to secure your data, including access restriction**

1. User information will be stored in database.
2. The Codewords are encrypted by using.
3. Email id and passwords will be encrypted by using hasing algorithms.

4. When creating an account verification will be done thtough email before storing into database.

5. The codewords will not seen by instructor and Admin.











 






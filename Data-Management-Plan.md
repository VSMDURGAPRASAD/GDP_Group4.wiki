## Data Management Plan  
### Summary of the data we need to store:
The data that is to be stored is related to the codewords, users, courses, and coursestudent. The list of the fields are as follows:  
Codewords : codewordset_type, codeword, is_sent.   
Users : email _id, password, fisrt_name, last_name, acc_created, last_seen, role.   
Courses : course_name, start_date, end_date, initial_survey, final_survey, course_created_date, codewordset_type.    
Coursestudent : email_id, course_name, codeword, is_displayed.
  
### Sample document to store in a non-relational database:
We are going to use MongoDB which is a non-relational database. The sample document is as follows:   
### Schema:  
 
#### Codewords:
var codewords = new Schema({   
     codewordset_type : {type : String, required : true},    
     codeword : {type : String, required : true},    
     is_assigned: {type : Boolean, default : false}   
});  

#### Sample document:    
[    
 {     
   codewordset_type : 'Large',          
   codeword : '[encrypted, hidden]',         
   is_assigned: true        
}     
]     

#### Users:
var users = new Schema({  
	email_id : {type : String, required: true},  
	password : {type : String},  
	first_name : {type : String},   
	last_name : {type : String},      
	acc_created : {type : Date},   
	last seen : {type : Date},
        role : {type : String}   
});    

#### Sample document:    
[    
 {     
   email_id : 'sneharao0806@gmail.com'    
   password : '[encrypted, hidden]',     
   first_name : 'Sneha',       
   last_name : 'Madhavaram',     
   acc_created : '2019-06-21T07:42:47',      
   last seen : '2019-06-21T08:56:59',      
   role : 'student'      
}        
]  
   
#### Courses:
var courses = new Schema({   
     course_name : {type : String, required : true},   
     start_date : {type : Date},    
     end_date : {type : Date},   
     initial_survey : {type : String},   
     final_survey : {type : String},   
     course_created_date : {type : Date, default : Date.now},     
     codewordset_type : {type : String}    
});

#### Sample document:     
[     
 {     
   course_name : 'GDP',      
   start_date : '2019-06-21T10:15:00',         
   end_date : '2019-10-21T10:15:00',        
   initial_survey : 'click here',        
   final_survey : 'click here',        
   course_created_date : 2019-06-19T11:15:15',          
   codewordset_type : 'Large'     
 }     
]            

#### Coursestudent:
var coursestudent = new Schema({     
     email_id : {type : String, required : true, unique : true},  
     course_name : {type : String, required: true},   
     codeword : {type : String},   
     is_displayed : {type : Boolean, default : false}  
});

#### Sample document:     
[     
{          
  email_id : 'sneharao0806@gmail.com',            
  course_name : 'GDP',                 
  codeword : [encrypted, hidden],                 
  is_displayed : true                 
}     
]

### Initial plans to secure your data, including access restriction**

1. User information will be stored in database.
2. The Codewords are encrypted by using.
3. Email id and passwords will be encrypted by using hasing algorithms.

4. When creating an account verification will be done thtough email before storing into database.

5. The codewords will not seen by instructor and Admin.


  

**Data Usage** 

1. When instructor,Students register with email,password they are stored in Admin table.

2. Students codewords are used for taking the Survey those codewords will Store in Student table.

3. Instructor information are stored in instructor table.The courses that need to be add/delete by instructor will be stored in Course table.

4. The email and percentage of codewords that student have recieved these are stored in  instructor table.

5. The Codeword set that are generate by instructor will be store in Codeword table.

6. In Course table Surveylinks that are done by students will be stored.

7. In Codeword table the Codeword that has been send by students will be stored.

8. In Student table the course names that students are registred will be stored.












 






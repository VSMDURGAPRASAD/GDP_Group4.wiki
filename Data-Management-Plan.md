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
	full_name : {type : String},   
        role : {type : String}   
});    

#### Sample document:    
[    
 {     
   email_id : 'sneharao0806@gmail.com'    
   password : '[encrypted, hidden]',     
   full_name : 'Sneha Madhavaram',     
   role : 'student'      
}        
]

#### Users Login  Details            
var user_log_details = new Schema({            
     email_id : {type : String, required: true},           
     acc_created : {type : Date},               
     last seen : {type : Date}             
});               

#### Sample document            
[             
 {               
   email_id : 'sneharao0806@gmail.com',           
   acc_created : '2019-06-10T10:15:15,               
   last seen : '2019-06-11T10:16:40
 }           
]            

   
#### Courses:
var courses = new Schema({   
     course_name : {type : String, required : true},       
     email_course : {type : String,required : true},       
     start_date : {type : Date},    
     end_date : {type : Date},   
     initial_survey : {type : String},   
     final_survey : {type : String},   
     course_created_date : {type : Date, default : Date.now},               
course_updated_date : {type : Date, default : Date.now},             
     codewordset_name : {type : String}    
});

#### Sample document:     
[     
 {     
   course_name : 'GRADUATED  DIRECTED PROJECT I SUMMER 2019',  
   email_course :' nathan@nwmissouri.edu',    
   start_date : '2019-06-21T10:15:00',         
   end_date : '2019-10-21T10:15:00',        
   initial_survey : 'click here',        
   final_survey : 'click here',        
   course_created_date : '2019-06-19T11:15:15',    
   course_updated_date" : '2019-06-19T11:15:15',               
   codewordset_name : 'Large_one'     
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
  course_name : 'GRADUATED  DIRECTED PROJECT I SUMMER 2019',                 
  codeword : [encrypted, hidden],                 
  is_displayed : true                 
}     
]

### Initial plans to secure your data:

* Users information will be stored in the database.
* The codewords and passwords are encrypted by using the hashing algorithm.
* Authentication is needed to view any data stored in the database or else access denied.
* As soon as a user creates an account, email authentication will be done before storing into database.         
* The codewords assigned to a student can't be seen by the instructor or an Admin.     
* The student can't see other students codewords.   
* Student has nothing to do with codeword set and has no access to it. 
* The instructor can't see particularly a student has seen the codeword or not.
* The instructor can't sneak peek into another instructor pages.
* Admin can't see the courses created by the instructor.
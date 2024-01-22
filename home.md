|**Programmable Web Project** <br/>   *Spring 2024*||
|:--------------------------------------: |:----| 
|**Group Number**|     |                        
|**Project title** | Job search site    |                       
|Author 1 name|Janne Uutela|                                              
|Evaluation mode |      |                   


### API overview  
- Joboffer crud
- User crud
- Some additional endpoints

### Main concepts  
The plan is to create a Job seach site backend with flask and the frontend with react/nextjs.  
The project will contain some endpoints that are open to all users, like the job announcements and other  
endpoints are behind login, like creating, deleting and editing the job announcements. This requires at least the User endpoints too.  


The database is most likely going to be a locally running sqlite in the server. If the requirements (at this point a bit unclear) include
deploying, I might have to reconsider this.  


### API uses  
Frontend client:  
- Fetch job offers without login.  
- Create, edit and delete job offers with login.  
- Register as user  
- Delete own account or edit
- Fetch addtional data from 3rd party apis, like weather, electric price etc.



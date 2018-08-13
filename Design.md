## Team6 Mini-LinkedIn:
### Problem statement:
This project is a platform to solve the job searching and employee hunting problem, which is the core part of LinkedIn or indeed.
#### Roles:
```Applicant```: user who is looking for a job.  
```HR```: user who is looking for an employee to work for him.  
```Customer Representative```: user who's working for our website. His duty is to answer questions for our website users.  
```CompanyManager```: user who is in charge of managing company main page in the mini linkedin where exhibits basic introduction, statistics and other related information about the company.  
Representative: a staff user to offer customer service to other normal users.  

We allow anonymous user to view jobs and companies and news. But to post job, or upload resume to the database, they have to log in.

#### Domain Objects:
```Profile```: The personal homepage. It is composed of personal experience, interest, resume, recommendation letter and skills. Applicant’s can save links to his Resume or personal website or set up his own Resume by completing an online form.  
```Jobs```: The open positions posted by HRs.  
```Friendships```: users can build connections with other users. Friends will appear in a friend list.
```Message```: users are able to send messages to their connected friends.   
```Application``` : applicants can apply for jobs posted in our website. Applicants can view all their applications and HRs who posted the jobs will be able to view a list of applicants who apply to the job.

#### Target audience:
The job market. We aim to help applicants to find a suitable and high-paid job as well as help Companies to find correct and skillful employee easily.

#### Solution proposal:

A user is allowed to add his Resume, including education background, working experience, skill sets,  accomplishments and interests to his profile. A user is also able to chat with others.

Both Applicant and HR inherit all features from user. HR has the ability to post new jobs.

Company profile shows company description, recent news from the company, and job positions available currently.

A job has job description, type, responsibilities, basic qualifications.

HR can chat with an employee. Both HR and employee can chat with Representative for customer service.

#### Data source (External API):
| API        | Reference |
| ------------- |:-------------:| 
| USAJOBS      | https://developer.usajobs.gov |
| NewsAPI     | https://newsapi.org/docs      |  
| Google Maps | https://developers.google.com/maps/documentation/      | 

---
Class Diagram:
![Class Diagram](https://github.com/eminenceG/BangorAveWeb/blob/jiabo/ClassDiagramTeam6.jpg)


Sequence Diagram:
![sequence diagram](https://github.com/eminenceG/bangor-ave-web/blob/master/SequenceDiagram.jpg?raw=true)



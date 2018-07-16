## Team6 Mini-LinkedIn:
### Problem statement:
This project is a platform to solve the job searching and employee hunting problem, which is the core part of LinkedIn or indeed.
#### Roles:
```Applicant```: user who is looking for a job.  
```HR```: user who is looking for an employee to work for him.  
```Employee```: user whose current job status is an employee.  
```CompanyManager```: user who is in charge of managing company main page in the mini linkedin where exhibits basic introduction, statistics and other related information about the company.  
Representative: a staff user to offer customer service to other normal users.  

We allow anonymous user to view company reviews, search jobs, find salaries and find resumes. But to post job, or upload resume to the database, they have to log in.

#### Domain Objects:
```Home```: The personal homepage. It is composed of personal experience, interest, resume, recommendation letter and skills. Applicant’s can upload pdf version of Resume or set up his own Resume by completing an online form.  
```Jobs```: The open positions posted by companies.  
```Company Reviews```: users can review companies and view companies’ reviews. It’s composed of a score, review title and review contents.  
```Message```: users are able to send messages to their connected friends.   
```News``` (if we have time): Every user is able to publish “tweets”. These will be pushed to other users who follows this user.   

#### Target audience:
The job market. We aim to help applicants to find a suitable and high-paid job as well as help Companies to find correct and skillful employee easily.

#### Solution proposal:

A user is allowed to add his Resume, including education background, working experience, skill sets,  accomplishments and interests to his profile. A user is also able to “tweet”.

Both Applicant and HR inherit all features from user. HR has the ability to post new jobs.

Company profile shows company description, recent “tweet” from the company, and job positions available currently.

A job has job description, type, responsibilities, basic qualifications.

HR can chat with an employee. Both HR and employee can chat with Representative for customer service.

#### Data source (External API):
Linkedin: login. Some job data if available, otherwise we may create some fake data.
Indeed: Job search API (if  our application is approved).
Facebook: login
Google: login
Google map : show position of the company
Twitter: login

---
Class Diagram:
![Class Diagram](https://github.com/eminenceG/BangorAveWeb/blob/jiabo/ClassDiagramTeam6.jpg)


Sequence Diagram:
![sequence diagram](https://github.com/eminenceG/bangor-ave-web/blob/master/SequenceDiagram.jpg?raw=true)



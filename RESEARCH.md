# Alternative Topics  
## Topic 1. Uber-delivery  
### problem statement:   
Many users want to buy goods from home without going outside, and some drivers with free time want to make money, stores want to make their goods available to more customers. This website will connect them together and meet their needs.
### Target audience: 
Users want to get goods from home. Merchants.
### Solution proposal: 
We will build a website, where users can buy goods from the stores on the website, and the goods will be sent to users directly, also, if the goods users want to buy are not available on the website, users can contact to drivers and ask them to help buy the goods from other stores like the stores on the yelp, and drivers will deliver those goods to users.
#### Roles:
Driver: Can receive the delivery tasks from users or sellers, get point every time they finish their missions, lose otherwise.  
User : Users can browse the stores nearby on the website and order goods on those stores directly or they can connect to drivers and give tasks to them if the goods isn’t available on the stores on website, they can ask drivers to buy the them directly from the stores that have that kind of goods. After that, they can comment on the stores or drivers they used.  
Sellers: Selling food, post tasks to drivers.  
Customer service: when user have trouble ordering goods, or seller and drivers want to delete the malicious comments, they can turn to customer service.
#### Domain Objects:
Stores  
Profiles of users, drivers, sellers respectively  
Tasks and missions  
goods

#### Data source (External API):  
Facebook: login  
Google: login  
Google Map:  
Yelp: get nearby stores. https://www.yelp.com/developers/documentation/v3/business_search


---

## Topic 2. Speonsor
 
### Problem Statement: 
A website where users (creators) can post their own art works such as articles, photographs, videos, games and so on. The creators are able to set some of their works free to access and others available only to speonsors. There are tourists who don’t pay any money, and they can access the free contents in the website and also follow creators. When a tourist pay for a particular creator, he becomes a speonsor of that creator and have access to all contents of that creator. The speonsor will also have access to the creator community where they can post about that creator like in a forum. The creator can set a particular user to become community-manager who is able to edit posts in the community.
 
### Target audience: 
People who has talents to create great contents like pictures or videos and want to make money from them and people looking for good contents and would like to support creators they like.
 
#### Roles:
Creators: Can post their art works, make posts free or not. Can be sponsored by other users.  
Tourists: Users who don’t pay for the creator so they can only view free contents.  
Speonsors: Users who pay for a particular creator become speonsors and have access to all contents and communities.  
Community-manager: Users assigned by the creator to manage the community.  
 
#### Solution Proposal:
We have two main roles, creator and audience. The creator can create a post, which we store in our database, and if they post videos, we use youtube API to store them. The speonsor inherits from the tourist and the manager inherits from the speonsor. The creator will have a personal page containing all posts and the speonsor will have a profile page showing who he has sponsored or following. Then community works like a forum that all sponsors can chat together. These messages will be stored in our database.
 
#### Domain Objects:
Front page of creators   
Profiles of tourists and speonsors and community-managers.  
Posts of creators.  
Posts of speonsors in the community.  
 
#### Data source (External API):
Facebook: login  
Google: login  
Youtube: play vedios  

---
## Topic 3. Mini-LinkedIn:
### Problem statement: 
This project is a platform to solve the job searching and employee hunting problem, which is the core part of LinkedIn or indeed. 
#### Roles:
Applicant: user who is looking for a job.   
HR: user who is looking for an employee to work for him.  
Company: a public account which displays its basic introduction, statistics and other related information about the company.  
Representative: a staff user to offer customer service to other normal users.  

We allow anonymous user to view company reviews, search jobs, find salaries and find resumes. But to post job, or upload resume to the database, they have to log in.

#### Domain Objects:
Jobs: The open positions posted by companies.  
News (if we have time): Every user is able to publish “tweets”. These will be pushed to other users who follows this user.  
Company Reviews: users can review companies and view companies’ reviews. It’s composed of a score, review title and review contents.   
Resume: Applicant’s can upload pdf version of Resume or set up his own Resume by completing an online form.  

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
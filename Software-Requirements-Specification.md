## Chapter 1
# Introduction
### 1.1 Purpose
Higher educational institute students often face difficulties to know the proper information regarding their
studentship status, determine what should be the best way to take courses or plan their academic career,
to calculate their cgpa, avail services ’like lost found’ and ’complaint box’ and evaluate courses and faculty
members remotely after the end of semester. Also the institute fails to provide effective advising options as
there are not enough advisors around to advise or for not having a better platform. That is why we plan on
developing this software to advise students for their upcoming courses and degree plan for certain educational
institutes and to facilitate various features as an one stop service platform.
### 1.2 Intended Audience
This document is intended for anyone in the development, managing and working for This software.
### 1.3 Intended Use
The SRS contains product descriptions, interface requirements and other functional and non-functional
requirements. Readers are requested to read the SRS document in the given sequence.
### 1.4 Product Scope
The purpose of this product is to let the students know information regarding their studentship, to help
them advise the graduation path and which courses to taken in next semester based on their previous course
history. It will take the students grades for individual courses and will calculate their CGPA. It will facilitate
features like ’lost found’, ’complaint box’ and ’course faculty member evaluation’ for the students.
### 1.5 Risk Definition
We are creating a software that will try to show studentship information, advise a particular student’s
future course plan based on their academic results and achievements, calculate CGPA and provide other
online features but as we are developing a knowledge based system so it has a risk of not going through all the
case scenario’s and advise false direction.

## Chapter 2
# Overall Description
### 2.1 User Classes and Characteristics

### 2.1.1 User Classes
* Student class
### 2.1.2
* User can calculate CGPA.
* User can see which courses they will be able to take.
* User will get a suggestion of courses for next semester.
* User will get full degree plan based on current graduation situation.
### 2.2 User Needs
* Log In/ Log Out.
* Student Information
* Calculate CGPA.
* Suggest user the class timing according to user preference
* Suggestion of subjects for next semester.
* Graduation Path.
* Report a problem.
* Faculty Evaluation

### 2.3 Operating Environment
The product will be an website which will advise students. So in backend we will use Django and we will
use sqllite3 for database. we will use HTML, CSS, bootstrap and for backend connection we will use jinja2
templeting script. for knowledge based AI integration we will use python, more precisely we will use a module
pyknow.
### 2.4 Constraints
*  This system will work on our existing technical infrastructure. In future new technologies may introduce.
*  The system will only use selective data set.
*  The system shall be available for 99.99% of the time.
*  It may advise false direction as this is knowledge based system.
### 2.5 Assumptions
*  User has good command over English.
*  User can basic terminologies like CGPA, Course Code etc
*  User has a device capable of accessing the student portal.
*  User must reliable internet connection.
*  User knows how to operate web application.


## Chapter 3
# Requirements
### 3.1 Functional Requirements
*  System must let the user to login and logout in the system using student id and password.
*  System must show the studentship information.
*  System must suggest user to take specific courses in next semester.
*  System must suggest user the class timings of next semester according to user’s preference.
*  System must show the user the full graduation path.
*  System must calculate the cgpa of user.
*  System must allow user to post something in ’lost and found’ and ’complaint box’.
*  System must allow user to do courses faculty evaluation.
### 3.2 Non Functional Requirements
### 3.2.1 Performance Requirements
In order to assess the performance of a system the following must be clearly specified:
*  Response Time : The application should load in less than 0.1second at all time
*  Workload : The system should be capable of supporting 80,000 users
*  Platform : Support for Multiple Devices  
### 3.2.2 Safety Requirements
The necessary data will be stored in a secondary/backup database in case of emergency. If there is a
loss/damage/harm to the web application, the important data can be found in the secondary/backup database.  
### 3.2.3 Security Requirements
This product will conserve the confidentiality of the users and its private data. It will also make sure of
other security options such as Session Management, Error Management, Authorization, Authentication etc.
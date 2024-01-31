## Intro into Splunk

### 1. What is splunk ? 
Splunk's software can be used to examine, monitor, and search for machinegenerated big data through a browser-like interface.
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/eb26a3e0-40cc-4293-b5bb-1c264bbf6556)



### 2. Using splunk web
 Splunk web is pre configured environment, there are three pre defined roles in splunk enterprise a. Admin - Full access b. Power - It will perform real time searches. c. User - user can access own knowledge object.

![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/0281af75-e4ae-4774-ab3e-11ec103ff257)



### 3. Using search
Search option is used to search the incident log with time span. Limiting a search by time is a key to faster result and is a best practice. E.g. We can look for apps that have been installed by searching install in the search bar

![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/8afa3951-4c70-42ab-86c2-d40fc20227a8)



### 4. Exploring Events
If we search the objects in filters by default the event will turn the list, filtered keyword would be highlighted and we can examine the logs with time span

![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/4854eaa0-249c-451a-91bd-6ceace868b21)



### 5. Using search term In filters we can use terms of keywords. E.g. fail*, failed, FAILURE
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/5cd1d680-86d4-4a4c-b2c7-be9d96f94970)

Search terms are not case sensitive and Booleans also we can use Boolean operations have an order of evaluation a. NOT b. OR c. AND Note: parenthesis () should be used.
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/8a8e3a30-4a96-4005-b82b-d123eabaa4de)
User can customize the filter as per the requirements.



### 6. What are commands? 
Search splunk language contain 5 component’s a. search term - Foundation of search query. b. commands - Commands is used to customize the log as per the need like charts, statistics and formatting. c. functions - How we need to display the charts and evaluate the results. d. arguments - It is the variables which we want to apply in the functions. e. clauses - It will group the result as per the requirement.

![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/dcc4bdbb-d599-4327-af5b-4498baa4daee)



### 7. What are knowledge objects? 
It is tools that help you discover and analyse the data, will be grouped in 5 categories . a.Data Interpretation b.Data classifications c.Data Enrichment d.Data Normalisation e.Data Model Knowleage object is use full for several reasons it can be create by one user and share with other user with permission granted. It is powerful tool for your deployment Data Interpretation - Fields
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/d05ed287-e42f-417e-b97a-7373fe61be9a)

![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/167d9f77-6f5a-44fe-82d8-acc089597e17)



### 8.Creating Reports Customize the report using visualization trick and statistics charts
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/c5348ba7-45ab-47ca-b160-08630098fb1c)



### 9. Creating Dashboards Creating new dashboard for User
![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/896431fc-ae8c-4c2b-a198-e3b640c3750c)



### 10.Dashboard Studio Classic Dashboard

![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/66783450-70df-4053-a2fb-ade82b8ab9fb)

![image](https://github.com/Deekshith19/Cybersec_lab/assets/56424454/ec581d48-8154-402d-a9e5-1f01483163a4)

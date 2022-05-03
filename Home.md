# High-level Requirements:
#### User
- As a user I want to upload photos with captions
- I want to vote for other photos
- I want to view old archives/galleries for selected theme
- I want to comment on photos
- I want to see real-time like counts - new uploads 
#### Host
- As a host I want to set the theme and final date of the contest
- I want to have control on when to stop voting
- I want to have the right to assign the next host
#### Admin
- As an admin I want full control of editing all the records.
***
# Design
## Motivation
The motivation behind writing this blog is that I was not satisfied with the current database and code architecture design. It felt like this design is not apt for my requirements. It was overkill or over engineered. It was generic layered architecture. Don't get me wrong, I'm not against layered architecture (Monolith💀). Infact, I will be continuing with layered architecture with some modifications. 

It's sad to see the general sentiment around the layered/monolithic architecture being old, slow, legacy... etc. Use microservices based on your requirements. Main scenarios are if some component/controller/Api is handling hi-traffic... Yes, that's an indication that it can be cut into a microservice and scaled independently. I don't think this project will have much traffic😄. But sure, I'd very much like to have a taste of microservice architecture.

***
## Philosophy
Now keeping that aside, I'd like to layout some philosophy to keep in mind while designing:
> _always keep things simple. elegant design need not be a fancy one_

Well, there is a tradeoff between keeping things simple and making them maintainable/reusable. 

> _make use of the fundamentals_

There are fascinating ways to use the fundamentals of programming. Access modifiers, inheritance, abstraction, encapsulation, polymorphism. While writing code we often keep everything `public` and that leads to a huge mess.

***

First let's do the REST-API stuff. We'll do the real-time stuff after that. So, where do we start the design from? Database models or Code Architecture?
It's just like the chicken and the egg question. But in this case, I think I can go with the _database first_ design. reason:
- I think _code first_ will be a clever idea if we are prototyping and we don't have a clear requirement.
- We have a clear requirement (yes there will be changes down the road).

## Database design
### Contest data
Let's go through the behavior of the application. There will be a host (it's a user who conducts the contest). The host decides the theme for a particular contest period. So, the important thing here is, theme and contest period are closely related. It might as well be kept on the same table. Let's think ... is there anything related to this?? well... You could say that every photo uploaded by a user is linked to this contest. But since this is a relational database, we can just reference the theme/contest table using a foreign key. Let's visualize it. Which is what I like

![image](https://user-images.githubusercontent.com/11271119/163241298-605c9958-3793-4120-9397-250a2a545eb9.png)
![image](https://user-images.githubusercontent.com/11271119/163242148-e5b047de-e680-42e5-9ed4-aab66dbb0b36.png)

I think this will do for now. We'll make modifications if needed. Let's move on to the next one,
### Submission data
This is the bread of this application😄. It's the data related to the photo uploading part. For now, let's call it a _submission_. So, a submission will have a `photo/image`, it has a `caption`, the `datetime` when it was uploaded, and a key to `reference` the _Contest_. Oh, I almost forgot, we need to reference the `userId` to know who uploaded it. Yeah, I know we haven't discussed the user table or user data. For now, let's imagine there is a table which has the required user data, and every user has a userId. And regarding the uploaded image... We are not going to store the image in the database. Reason being its expensive. We may use file system or a cloud service for that matter (I have my eyes on Azure blob storage we'll dive into it later) Visualization time!!!

![image](https://user-images.githubusercontent.com/11271119/163250683-2754a79a-1109-47c2-9d23-4d38d084974f.png)
![image](https://user-images.githubusercontent.com/11271119/163250614-de62075b-b26e-437f-a28f-0f16300da5ec.png)

### Vote data
And this might be the butter of the application. In a contest, a user can select their top three favorite submissions. The first pick will carry the most points, then the second pick and the third pick. Let's call it _VoteInfo_. So, a _VoteInfo_ has three references to submissions, it also needs `ContestId` to know which contest is the vote for. `userId` of who is voting. Yup... I think that's all we need here for now.

![image](https://user-images.githubusercontent.com/11271119/163258367-6074f166-5383-4488-8b27-26dd7728d5cf.png)
![image](https://user-images.githubusercontent.com/11271119/163258492-7586b884-c2eb-4f6b-9ecf-77aa8a02c5ee.png)

### Score data
I can save the score of each submission in a different table. Whenever someone votes on a submission, its score table gets updated. And the UI can fetch this table to display each score. Let's call it _Score_, it will have a submission id referring to which submission's score it is and a score to save the score value. Pretty straightforward stuff.

I am not fully sure if I should use another table or just save the score in the submission table itself. The reason I went with a separate table is that:
* I want to treat score calculation independently, 
* I don't want to intertwine this logic with the submission details
* I plan to use notification mechanisms to update the clients with the score in Realtime (gRPC or SingnalR).

The last point is the main reason I am inclined to decoupling score detail from submission table. But still all these can also be achieved in other way too. I think these are the type of decisions that one can take from experience.

![image](https://user-images.githubusercontent.com/11271119/164978143-d9621b6a-d52e-49ab-9082-3e2faea8d32e.png)
![image](https://user-images.githubusercontent.com/11271119/164978194-ceecf563-94c3-4aae-b1fd-71205ae57b86.png)

### File Table

This is the last important piece of the database remaining. This is a simple one. Basically, it maps the fileId to the respective file, in our case it's the image.

![image](https://user-images.githubusercontent.com/11271119/166464443-bb939361-a7f9-444d-98b7-e8df09db2de5.png)
![image](https://user-images.githubusercontent.com/11271119/166464679-97097eb7-9520-41a4-a203-6edb6df03fb4.png)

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

It's sad to see the general sentiment around the layered/monolithic architecture being old, slow, legacy... etc. Use microservices based on your requirements. Main scenarios are if some component/controller/Api is handling hi-traffic... Yes, that's an indication that it can be cut into a microservice and scaled independently. I don't think this project will have much traffic😁. But sure, I'd very much like to have a taste of microservice architecture.

***
## Philosophy
Now keeping that aside, I'd like to layout some philosophy to keep in mind while designing:
> _always keep things simple. elegant design need not be a fancy one_

Well, there is a tradeoff between keeping things simple and making them maintainable/reusable. 

> _make use of the fundamentals_

There are fascinating ways to use the fundamentals of programming. Access modifiers, inheritance, abstraction, encapsulation, polymorphism. While writing code we often keep everything `public` and that leads to a huge mess.

***

First let's do the REST-API stuff. We'll do the real-time stuff after that. So, where do we start the design from? Database models or Code Architecture?
It's just like the chicken and the egg question. But in this case, I think I can go with the database first design. reason:
- I think "code first" will be a clever idea if we are prototyping and we don't have a clear requirement.
- We have a clear requirement (yes there will be changes down the road).

## Database design
Let's go through the behavior of the application. There will be a host (it's a user who conducts the contest). The host decides the theme for a particular contest period. So, the important thing here is, theme and contest period are closely related. It might as well be kept on the same table. Let's think ... is there anything related to this?? well... You could say that every photo uploaded by a user is linked to this contest. But since this is a relational database, we can just reference the theme/contest table using a foreign key. Let's visualize it. Which is what I like

![image](https://user-images.githubusercontent.com/11271119/163241298-605c9958-3793-4120-9397-250a2a545eb9.png)
![image](https://user-images.githubusercontent.com/11271119/163242148-e5b047de-e680-42e5-9ed4-aab66dbb0b36.png)



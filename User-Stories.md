User stories are a way to capture a system's functional requirements.

From [Wikipedia](http://en.wikipedia.org/wiki/User_story)
> a user story is one or more sentences in the everyday ... language of the end user ... 
> that captures what a user does or needs to do...

> User stories are a quick way of handling customer requirements without having to create 
> formalized requirement documents and without performing administrative tasks related to 
> maintaining them.

For FindingAids, we write user stories to quickly and efficiently 
capture the 'who', 'what', 'where' and 'why' of a functional requirement. 

## Templates
We use two templates for writing our user stories.
They are semantically the same, but some authors may prefer one or the other

- "As a who where, I what because why."
- "As a role where, I want goal/desire so that benefit."

## The Users
- NYU administrator
- NYU undergraduates
- NYU graduate students

## The Stories: Examples
- As an NYU faculty member in New York, I want to get the full text of my
  discovered electronic resource so that I can continue my research.
- As a Courant faculty member in my office, I want a discovered book 
  that's currently available delivered to the Courant library, so I can 
  continue my research without a trip to Bobst. 

## The Stories

### Rooms application administrator
- I manage all facets of the application from the backend user interface, I update rooms, I generate reports, I make other users into admins, I schedule closures. To lighten my workload I need a way to flag certain users as admins for a given group of rooms, say all New York graduate rooms, this way I can hand off the reins of managing NY graduate rooms while I continue to handle the other top-level business.

### New York based NYU administrator
- As an NYU employee in NY I am responsible for keeping the list of graduate classes up to date. When I login to the Rooms application I expect a clear way to see how I can handle the rooms. Additionally since this application also has rooms for undergraduate students and shanghai students, which I can see since I'm a global administrator, I need a way to quickly filter out only the rooms which I am currently working on.

### Shanghai based NYU administrator
- I am a staff member in Shanghai and I manage the rooms for our students here. When I login and go to manage the rooms I only want to see the rooms which I can manage, not all the New York rooms, etc.

### Administrator
- I help a lot of students who have trouble with booking rooms. Sometimes they say they booked a room and accidentally cancelled it, then when they went back in they couldn't rebook the room. Sometimes they say they made a reservation and when they went to the room someone showed them an identical reservation. I need a way to view a detailed history of each user's bookings, past, present and deleted. 

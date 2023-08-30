# Home page

### route - /

On Home page we can see all rides available, including our own, of course we can not make a reservation of our own ride. If there are no rides in database,  page will be empty, or in other words, page will consist of only header. That is why data.sql file is there, in backend repo, to provide some dummy data.
To make a reservation user has to click on _**make a reservation**_, after that modal will open, in which he can enter number of seats he requires. User is required to be registered and, of course, logged in in order to make a reservation. If user is not logged in, instead of _make a reservation_ there will be _**login to make a reservation**_ message. In case there are no more available seats for one of the rides, message _**No more space available**_ will be displayed.

In the top right corner, if the user is not logged in, he can see **register** and **login** buttons, otherwise he will have his username displayed which represents dropdown menu with **Profile** and **Logout** items in it. Profile button leads to profile page on which user can see details about his rides and reservations.

In header, if user is logged in, **Add ride** button will appear, allowing him to create a new ride. User can add rides from his profile page as well.

![HomeFE](https://github.com/Bejn0/Carpooling_WebApp_FE/assets/90055500/b9a7efa5-8c31-4795-a15c-5153e311d1f8)



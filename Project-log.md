Here you can see an overview of my process from day to day.

## Day 1 (Monday October 14th)
Had to work, I did some research on different JavaScript frameworks in the evening and found out that I wanted to do something with Preact, mainly because of its resemblance of React and the very small bundle size (yeah, I care about performance a lot you know...)

Issues closed this day:
* [Find a suitable framework to work with](https://github.com/kriskuiper/frontend-applications/issues/1)

## Day 2 (Tuesday October 15th)
This day was all about getting started with my framework. I started with installing a Preact starter template and delete all testing files since I don't need it for this project. Testing would be more of a nice to have.

In the afternoon I presented my concept, all went well. After the presentation I decided to work on a 'Hello world' example in Preact so I could get the hang of the basics of the framework. Also I set up deployment configuration.

Issues closed this day:
* [Set up dev environment](https://github.com/kriskuiper/frontend-applications/issues/2)
* [Create hello world](https://github.com/kriskuiper/frontend-applications/issues/3)
* [Set up deployment configuration](https://github.com/kriskuiper/frontend-applications/issues/4)

## Day 3 (Wednesday October 16th)
This day was about coming up with a concept that I had to present in the afternoon. After some struggling I eventually came up with a nice concept: [insert name]. [insert name] is a web app where students can put there own expositions together using a certain theme. They can see their own expositions and show them to others. Also I've defined a feature list for the application, prioritized using MoSCoW.

Issues closed this day:
* [Think of a concept to build](https://github.com/kriskuiper/frontend-applications/issues/5)
* [Define MoSCoW prioritized feature list](https://github.com/kriskuiper/frontend-applications/issues/6)

## Day 4 (Thursday October 17th)
I started the day thinking of some themes to base my application around. After I got the theme names in place I decided to work on queries to the database to get the right data for each theme. Before I started writing queries I formulated the data as questions so it was easier to set up the queries to the database. 

First I wanted to do six different queries to the DB, then I decided that would be too much of a pain to do six different queries that are written right, that's not the goal of the course after all. In the end I wrote four queries, one for each theme option in my application.

Issues closed this day:
* [Come up with theme names for expos](https://github.com/kriskuiper/frontend-applications/issues/8)
* [Write queries for all objects under theme x](https://github.com/kriskuiper/frontend-applications/issues/9)

## Day 5 (Friday October 18th)
This day I had a weekly conversation with the teachers about my progress. Also I had some thoughts about how to manage the state of my application. I decided to go with a state management library: Redux. This way I can manage the state of my application centrally and call and set the state from anywhere in my application.

> There were no issues closed this day, just WIP

## Day 6 (Wednesday October 23rd)
On this free day in my vacation I worked on finishing the state management all together and getting the flows of my application right using Redux as state manager. I started with configuring the right actions and reducers. Therefore I had to refactor some code to make it simpler, my first implementation was layed out way to complex. 

When I had all the state management in place I worked on implementing pagination, since getting 100.000 results in one call would take a lot of time I decided that it would be better to load about 24 results at first and when the user clicks on 'load more' the next 24 results should be loaded and appended to the first 24. This improves the percieved performance.

Also I made it able to give your expo a name, add results to the expo and save the expo in the users' expo's which are shown on the expos page. <= There is still a bug here though, going to fix that on Monday.

Using `preact-redux` was a bit of a pain when working with pagination. Seems like [there's a bug in v2.1.0]() which I was using. I discovered that `mapStateToProps` was only called on instatiation of a component, and not after updating state. So at first it looked like my pagination failed to update the component. After I reverted back to v2.0.3 as described in [this issue]() and everything worked.

Issues closed this day:
* [Add pagination]()
* [Read and write expos to local storage]()

## Day 7 (Monday October 28th)


Issues closed this day:
* [Sketch some workable designs]()
* [Can't delete results from currentExpo after one is sent to storage]()
Of course the app needs some sort of state management (a.k.a. where the state gets pushed to and gotten from). I thought how data would be managed within my application.

## The problem of multiple routes
I struggled with understanding how the routing works. Especially if we talk state management. At first I wanted to give every component it's own state, later I found that an ugly way to do things and all state of one component would be gone if it's unmounted.

Then I thought I could do it by letting `app.js` manage all data, that would also be a bit ugly because I constantly have to emit events or something to app and then do something with it there. I decided I want to manage my state centrally to in the end improve the simplicity and ease of maintenance of my application.

## Using a state management library
So I chose to use a state management library, more specifically Redux, to manage all the state. Using a state library meant I had to pull it in from npm, set up a 'store' folder with actions that can be dispatched, a store where all state is contained and 'reducers' that handle off actions.

This way I can alter the state from every component without having to pass props around and can use state items in every page or component that I need it. While setting up the Redux store was more overhead in the beginning I benefit from it on the long run because it improves the simplicity of my application overall.

When I now want to add state to my application all I have to do is extend the Store's state, add an action to alter the state and I can dispatch that action from every component or page that I want.
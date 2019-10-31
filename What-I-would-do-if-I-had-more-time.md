If I was given more time I would also do the following things, all of them are currently nice to have tickets in my backlog:

1. **Let the user filter and sort results:**
It would be nice if the user can sort and filter the results they get from the database. This way a user can navigate easier through the massive amount of results.

2. **Lazy load more results on the fly:**
Currently the user has to click a 'load more' button to load more results. It would be nice if the results are being fetched once the user is almost at the last row of the current results. On the other hand this is like implementing a dark pattern since the power of loading more results is no longer in the users' hands.

3. **Set up a Netlify function to query the API:** Mostly for API security reasons. Right now the endpoint can be seen from the network tab. Would be nice if this is safely behind a serverless function wall.

4. **Add serverside rendering:** This reduces loading time for the client. Also it improves SEO for my application. The most important point to do this though is performance gains.

5. **Make it a PWA:** The app already is built mobile first. Also for performance reasons. Cornerstones for this are already in place since results and expos are being dumped in session- and localStorage.

6. **Add navigation:** Would be nice if there was some way to navigate through the application instead of just following the flow.
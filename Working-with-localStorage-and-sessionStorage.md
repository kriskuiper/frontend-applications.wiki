The app uses `localStorage` and `sessionStorage` to keep expo's and results persistent after a page refresh. Expos, as well as the expo title get stored in localStorage when a user saves an expo. Results are not only being stored in the Redux state, but also in sessionStorage when a user loads new results. When a user refreshes the page, the app gets the last fetched results from localStorage.

Also, localStorage keeps track of the page number since it needs a certain offset when the user clicks on 'load more'

## Why I use localStorage AND sessionStorage
At first I only stored the expos in localStorage because expos need to be saved somewhere ofcourse, otherwise they wouldn't show up on the expos page. After I had figured out how to store things in localStorage I thought that it would be nice for the user to be able to refresh the page without results being lost.

I wanted to do this in localStorage as well but then thought that I would be abusing localStorage if I stored results in there that don't need to be as persistent as the expos. Then I started to look at alternatives and stumped upon sessionStorage. 

In sessionStorage the data is stored until the end of the session. That means that when a user closes the browser, the results are gone. This isn't a shame because I assume that the user would make a new collection when they've closed the browser. Using sessionStorage for this purpose means I'm not using unnecessary browser storage in comparison to if I was using localStorage, this keeps my application more lightweight, as it should be.
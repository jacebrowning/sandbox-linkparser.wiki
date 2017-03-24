> A) Write a function (JavaScript, Python, or Scala)
The function must accept a list of URLs and return a subset of those links that are either written incorrectly or do not return a success status code, along with a way to identify what was wrong with each link. 

> B) Write a front-end single page app (JavaScript + React*)
The application must include a form with a single input for a valid URL. Submitting the form will request the URL, and the application must parse the HTML response, generate a list of links contained on the page, and display the list beautifully in the UI.

I chose to combine the two challenges into a single full-stack application using Flask as the backend and React as the frontend. Prior to this exercise, I had not experience with React.

The final solution can be seen running on Heroku: https://linkparser.herokuapp.com

> Could the function be improved if the same list of links is being passed in many times, and what are the tradeoffs?

The results of the link validation and parsing could be cached so that results can be returned quicker to the user. The primary tradeoff is that if the link contents change, the user will see stale results. This could be mitigated by expiring the cache periodically. Caching doesn't seem critical for this project because the link results are typically returned in less than a second.

> How might the function be written to process arbitrarily long lists of links?

I didn't implement this due the the time constraints, but the backend should be able to process multiple links in parallel using `asyncio`. It could also read the list of links to process from a message queue if there are too many links to send via HTTP.

> How might this function be exposed as an HTTP API to be used by a front-end application?

I have implemented this in my solution.

> How might the application handle poorly formatted HTML?

Currently, my application simply logs DOM parsing errors to the console. There may be more advanced parsers available that have some level of fault tolerance. Error messages on poorly formatted HTML should be reported to the user.

> If you solved challenge A as well, how might it hook into challenge B, and what would the UI look like to display successful and failed validation?

I have implemented this in my solution.
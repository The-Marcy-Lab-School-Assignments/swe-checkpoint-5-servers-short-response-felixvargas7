# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**
A server, is an application that receives a **request**, and returns a **response**. These two features play parts in the HTTP request-response cycle, which is a broad overview of the processes from when a user requests information, and then receives information.

This cycle starts with a user request, which could be entering the URL for a webpage. The request has a URL, an HTTP method, headers showing **metadata**, and an optional body with more information about a client. The server receives this request, and after running logic needed, such as calculations or database reading, it creates a response. The response includes a **status code** indicating the state of the response, a header with more metadata, and a body with data. The client then receives the response with these components, parses the body of the response, and performs an action iwht it, such as rendering content.

A good way to picture this would be when you type in Google.com to your browser. You send a request to Google, with a GET method, header with metadata, and URL, to get the page information. The server, Google, then reads the request and retrieves the data you need, and creates a response with a header, status code (200 if successful), and body. This response is then sent to your browser, which then reads the status code, parses the body and shows you the home page of Google.

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**
In Express, **middleware** refers to the functions in your server that handle any logic before we reach endpoints. Compared to a regular controller, middleware performs server-side actions on requests that provide utility for developers. Middleware utilizes the `next()` component, which allows the request the middleware is handling to be passed on to the next middleware or controller. An example of when middleware is useful is for logging routes, which provide developers with a clear history of all requests. This is useful in case a bug or error occurs in the code, allowing us to pinpoint where exactly the error occured, and subsequently fix it.

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**
**API keys** are used to access API resources and retrieve information. API keys verify a developers identity, and as a result should be kept invisible to the corresponding developer. When you have API keys in client-side code, such as in GitHub open source code or using the inspector tool in a browser, it is available for public users to see and potentially steal. Some APIs charge you for each request, so having an API key stolen could result in unwanted expenses accruing. We prevent this situation from occuring by using a **Proxy Server Strategy**. This strategy involves making the server the middleman or proxy between the client and the API server. The server takes a request, sends it's own request to the API _with_ the API key, and receives a response from the API server, which we then take and send data back to the client as a response.

To properly implement this, we use an environment variable for our API key. We create a `.env` file, which we then place our API key in. To use this environment variable in our code, we use `dotenv` modules from npm. `dotenv` uses a method `.config()` to find `.env` files and load them in a special object `process.env` object. We must make sure to have the `.env` file listed in `.gitignore`, so that GitHub is not able to view the `.env` file.

We use environment variables because most server hosting services provide a way for developers to upload a `.env` file without needed those values to be stored in GitHub.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**
Three things to check to debug this issue:

1. Check "catch-all" middleware - Middleware for a `404` error must be placed after all other defined routes/middleware. Misplacing it could result in a request being intercepted before it reaches the desired handler.

2. Confirm Server is Running - Checking to see if the Express server is running and listening and the correct port. If `nodemon` is not installed, changes and code are seen only by restarting a server

3. Define Route with `app.patch()` - Verify that there is an explicitly route handler for the PATCH request with `app.patch()`. Express requires creating separate handlers for each method.

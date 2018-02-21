- NodeJS is not only for the server side. It is primarily used in server application but it can be installed on almost any machine and used for any purpose, including running apps in your PC or even tablet, smartphone, or microcomputer.

- Opensource project for reference:   
> https://github.com/Silverkeytechnology/Kole  
> https://github.com/bsspirit/nodejs-demo

- Hello World application:
Create a file name hello.js with the following content:
```
const port = 8124;
const host = "127.0.0.1";
const http = require('http');
const server = http.createServer((request, response) => {
   response.setHeader(200,{'Content/type': 'text/plain'});
   response.end('Hello World\n');
});

server.listen(port, host, ()=>{
   console.log('Server running at: http://{$host}:{$port}');
});
```
## Useful Command Lines (using Windows PowerShell)
> pwd: to know current directory  
> ls: list all files and folders in the current directory  
> cd\\: to come back to the root directory

## Express Router
* Is an application provided by expressjs to do all the routing stuff. It provides us with the routing APIs: use(), get(), param(), route().
* Some examples of express router capabilities:
  + basic routes
  + site section routes
  + route middleware
  + route with parameters
  + login routes
* Using router, we are allowed to make our applications more modular and flexible by creating multiple instances of the Router and applying them accordingly. Example:
``` 
var studentRouter = express.Router();  
studentRouter.get('/',(req, res)=>{
   res.send('Welcome to the dashboard');
});
...
app.use('/api/students/', studentRouter);

```
* **Route Middleware**
   + In express, route middleware is a way to do something before a request is processed. It could be things like checking if the user is authenticated, logging data for analysis, or anything else we'd like to do before we actually send information to our user.
   + This middleware must be added to the Router using the API use() before other routes of this Router are defined. Example: 
``` 
studentRouter.use((req,res,next)=>{
   // log each request to the console
   console.log(req.method, req.url);
   // continue doing what we are doing and go to the route
   next();
}); 
```
* **Route Middleware for Parameters**
   + To get the url with parameters and processed them before a request is processed we can use the param() middleware. Example:
```
studentRouter.param('id', (req, res, next, name) => {
   // do validation on name here
   
   // after validation add the new value to the req
   req.name = name;
   next();
});
```
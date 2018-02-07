- NodeJS is not only for the server side. It is primarily used in server application but it can be installed on almost any machine and used for any purpose, including running apps in your PC or even tablet, smartphone, or microcomputer.

- Opensource project for reference:   
> https://github.com/Silverkeytechnology/Kole  
> https://github.com/bsspirit/nodejs-demo

- Hello World application:
+ Create a file name hello.js with the following content:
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

## Connect to MySQL
First, we need to install mysql and add mysql module to our project  
> npm i --save mysql


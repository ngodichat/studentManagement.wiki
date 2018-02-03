- NodeJS is not only for the server side. It is primarily used in server application but it can be installed on almost any machine and used for any purpose, including running apps in your PC or even tablet, smartphone, or microcomputer.

- Opensource project for reference: https://github.com/Silverkeytechnology/Kole

- Hello World application:
+ Create a file name hello.js with the following content:
```
var http = require('http');
http.createServer(function(request, response) {
   response.writeHead(200,{'Content/type': 'text/plain'});
   response.end('Hello World\n');
}).listen(8124);

console.log('Server running at: http://127.0.0.1:8124');
```
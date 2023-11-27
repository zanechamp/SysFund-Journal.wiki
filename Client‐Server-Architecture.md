1. What is Client-Server architecture?
The design for a Client-Server web model. The architecture decides how data travels from the client through the web to the server, and vice versa. Client-Server refers to the two end points: the client (web user) and the server (web server).

2. Where does PHP and ASP code gets executed? Can you access to code from these programming languages from your web browser?
PHP and ASP code get executed on the web server. The browser records and sends the input, which is then processed through code on the server itself. You can't access most PHP or ASP code from your web browser.

3.  Where does JavaScript code gets executed? Can you access to code from this programming language from your web browser?
JavaScript is executed in your browser. Your browser requests the JavaScript code w/ the HTML, and then loads it locally. You can access JavaScript from your browser.

4. What is client-side storage? What is the difference between cookies and IndexedDB?
Client-Side storage is data storage located on the client's end. Cookies and IndexedDB are both client-side storage located on the client's web browser. Cookies are typically sent with the web request, meaning before the page has loaded. IndexedDB, however, isn't accessed until the site has fully loaded.
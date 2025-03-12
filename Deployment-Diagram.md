
![diagrama drawio](https://github.com/user-attachments/assets/db5c76ba-3b73-4c40-8c7b-866c489d3106)

The diagram represents the deployment architecture of the *Antojos EAFIT* web application. It consists of three main parts:  

**1. Client**
Includes a Web Browser that accesses the application via HTTP/HTTPS.
The application is displayed through an HTML Web Page styled with CSS (Theme).

**2. Web Server**
Uses Apache as the web server to handle HTTP requests.
Django acts as the backend framework, processing requests and responses.
uWSGI functions as an application server, facilitating communication between Apache and Django.
Django Template manages web page rendering.
Controllers (Views) handle business logic and system responses.
Django REST Framework (API) enables the creation of web services for database interaction.
Data Model defines the structure of the stored information.
A connection to MongoDB is established as the database.

**3. Database Server**
MongoDB is used as the database, where the necessary data collections for the application are stored.
The data flow follows this path:

- The user accesses the application from their browser.
- Apache receives the request and forwards it to Django via uWSGI.
- Django processes the request, accessing the database if necessary.
- The response is generated and sent back to the browser.

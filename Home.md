# UPLOADING FILE ATTACHMENT USING multer and Nodejs

**Steps**
1. Create UI
2. Create Function that will handle the uploaded file.
3. Save the file attachment in the server

### Multer
When a web client uploads a file to a server, it is generally submitted through a form and encoded as multipart/form-data. Multer is middleware for Express and Node.js that makes it easy to handle this multipart/form-data when your users upload files. 

## multipart/form_data
HTML forms provide three methods of encoding.

application/x-www-form-urlencoded (the default)
multipart/form-data
text/plain
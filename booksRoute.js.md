- Line 1: Imports the Express framework, which is a popular web application framework for Node.js.
- Line 2: Imports the "Book" model from the specified file path.
- Line 4: Creates an instance of an Express Router.
- Line 6: Request Handling:
   - Listens for a POST request at the root endpoint ('/') using the Express router.
- Line 7:Try catch statement with 2 arguments request and response.
 - Line 8: If statement
- Line 9 - 11: Checks if the required fields (title, author, publishYear) are missing in the request body.
- Line 13 - 14: If any required field is missing, it responds with a 400 Bad Request status and a corresponding error message.
- Line 17 - 21: If all required fields are present, creates a new book object (newBook) using the data from the request body.
- Line 22: Uses the `Book.create()` method to add the new book to the database (assumes a database model named `Book`).
- Line 23: If the book is successfully created, responds with a 201 Created status and sends the created book as the response.
- Line 25: If any errors occur during the process, catches the error, logs it to the console.
- Line 26: Responds with a 500 Internal Server Error status along with an error message to the client.
- Line 31: Listens for a GET request at the root endpoint ('/') using the Express router
- Line 33: Retrieves all books from the database using the Book.find({}) method.
- Line 35: Responds with a 200 OK status.
- Line 35 - 39: Returns a JSON object containing the count of books and an array of book data.
- Line 41: If any errors occur during the process, catches the error, logs it to the console.
- Line 42: Responds with a 500 Internal Server Error status along with an error message to the client.
- Line 48: Listens for a GET request at the endpoint with a dynamic parameter ':id' using the Express router.
- Line 50: Extracts the 'id' parameter from the request parameters.
- Line 51: Retrieves a specific book from the database using the Book.findById(id) method.
- Line 52 - 54: If the book is not found, responds with a 404 Not Found status and an error message.
- Line 55: If the book is found, responds with a 200 OK status. Returns a JSON object containing the details of the retrieved book.
- Line 58: If any errors occur during the process, catches the error, logs it to the console.
- Line 59: Responds with a 500 Internal Server Error status along with an error message to the client.
- Line 64: Listens for a PUT request at the endpoint with a dynamic parameter ':id' using the Express router.
- Line 66 - 70: Checks if the required fields (title, author, publishYear) are missing in the request body.
- Line 70 - 74: If any required field is missing, responds with a 400 Bad Request status and a corresponding error message.
- Line 76: Extracts the 'id' parameter from the request parameters.
- Line 77: Updates a specific book in the database using the `Book.findByIdAndUpdate(id, request.body)` method.
- Line 79 - 81: If the book is not found, responds with a 404 Not Found status and an error message.
- Line 83: If the book is updated successfully, responds with a 200 OK status and a success message.
- Line 85 - 88: If any errors occur during the process, catches the error, logs it to the console. Responds with a 500 Internal Server Error status along with an error message to the client.
- Line 92: Listens for a DELETE request at the endpoint with a dynamic parameter ':id' using the Express router.
- Line 94: Extracts the 'id' parameter from the request parameters.
- Line 96: Deletes a specific book from the database using the `Book.findByIdAndDelete(id)` method.
- Line 98 - 100: If the book is not found, responds with a 404 Not Found status and an error message.
- Line 102: If the book is deleted successfully, responds with a 200 OK status and a success message.
- Line 104 - 107: If any errors occur during the process, catches the error, logs it to the console. Responds with a 500 Internal Server Error status along with an error message to the client.

```javascript
1 import express from 'express';
2 import { Book } from '../models/bookModel.js';
3
4 const router = express.Router();
5 // Route for Save a new Book
6 router.post('/',async (request, response)=>{
7    try {
8        if(
9            !request.body.title ||
10            !request.body.author ||
11            !request.body.publishYear
12            ){
13                return response.status(400).send({
14                    message: 'Send all the required fields: title, author, publishYear',
15                });
16            }
17            const newBook = {
18                title: request.body.title,
19                author: request.body.author,
20                publishYear: request.body.publishYear,
21            };
22            const book = await Book.create(newBook);
23            return response.status(201).send(book);
24    } catch (error) {
25        console.log(error.message);
26        response.status(500).send({message: error.message});
27    }
28 } )
29
30 // Route to get the all the books from the database
31 router.get('/', async (request, response)=>{
32    try {
33        const books = await Book.find({});
34
35        return response.status(200).json(
36            {
37                count: books.length,
38                data: books
39            });
40    } catch (error) {
41        console.log(error.message);
42        response.status(500).send({message: error.message});
43    }
44 });
45
46
47 // Route to get the the book from the database by id
48 router.get('/:id', async (request, response)=>{
49    try {
50        const { id } = request.params;
51        const book = await Book.findById(id);
52        if(!book){
53            return response.status(404).send({message: 'Book does not exist'});
54        }
55        return response.status(200).json(book);
56
57    } catch (error) {
58        console.log(error.message);
59        response.status(500).send({message: error.message});
60    }
61 });
62
63 // Route to update a book
64 router.put('/:id', async (request, response)=>{
65    try {
66        if(
67            !request.body.title ||
68            !request.body.author ||
69            !request.body.publishYear
70        ){
71            return response.status(400).send({
72                message: 'Send all required fields: title, author, publishYear'
73            });
74        }
75
76        const { id } = request.params;
77        const result = await Book.findByIdAndUpdate(id, request.body);
78
79        if(!result){
80            return response.status(404).json({message: 'Book not found'});
81        }
82
83        return response.status(200).send({message: 'Book updated successfully' });
84
85    } catch (error) {
86        console.log(error.message);
87        response.status(500).send({message: error.message});
88    }
89 })
90
91 // Route to Delete a book
92 router.delete('/:id', async (request, response)=>{
93    try {
94        const { id } = request.params;
95
96        const result = await Book.findByIdAndDelete(id);
97        
98        if(!result){
99            return response.status(404).send({message: 'Book not found'});
100        }
101
102        return response.status(200).send({message: 'Book deleted successfully'});
103
104    } catch (error) {
105        console.log(error.message);
106        response.status(500).send({ message: error.message });
107    }
108 });
109 export default router;
```
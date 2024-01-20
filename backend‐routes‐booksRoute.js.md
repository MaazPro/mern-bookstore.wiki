- Line 1: Imports the Express.js framework into the current file/module.
- Line 2: Destructures the Book object from a module located at 
- Line 4:  Creates a new router object using the `Router` function provided by the Express.js framework.
- Line 6: Defines a route for handling HTTP POST requests at the root path ("/"). The route callback is an asynchronous function that takes the request and response objects as parameters.
- Line 8 - 16: Checks if the required fields (title, author, publishYear) are present in the request body. If not, it sends a 400 Bad Request response with a message.
- Line 17 - 21: If the required fields are present, it creates a new book object (`newBook`) using the data from the request body.
- Line 22: Uses the `Book` model's `create` method to insert the new book into the database asynchronously.
- Line 23: If the book creation is successful, it sends a 201 Created response with the created book data.
- Line 24 - 27: If there's an error during the process, it logs the error, sends a 500 Internal Server Error response, and includes an error message in the response.
- Line 31: Defines a route for handling HTTP GET requests at the root path ("/"). The route callback is an asynchronous function that takes the request and response objects as parameters.
- Line 33:Uses the `Book` model's `find` method to retrieve all books from the database. The result is stored in the `books` variable.
- Line 35 - 39: Sends a 200 OK response with a JSON object containing:
     - `count`: The number of books retrieved.
     - `data`: An array of book objects.
- Line 40 - 43: If there's an error during the process (e.g., database connection issue), it logs the error, sends a 500 Internal Server Error response, and includes an error message in the response.
- Line 48: Defines a route for handling HTTP GET requests with a dynamic parameter `:id`. The route callback is an asynchronous function that takes the request and response objects as parameters.
- Line 50: Extracts the `id` parameter from the request's URL using `request.params`.
- Line 51: Uses the `Book` model's `findById` method to retrieve a specific book from the database based on the extracted `id`.
- Line 52 - 54: Checks if a book with the specified `id` exists. If not, it sends a 404 Not Found response with a message indicating that the book does not exist.
- Line 55: If the book exists, it sends a 200 OK response with a JSON object representing the book.
- Line 57- 60: If there's an error during the process (e.g., database connection issue), it logs the error, sends a 500 Internal Server Error response, and includes an error message in the response.
- Line 64: Defines a route for handling HTTP PUT requests with a dynamic parameter `:id`. The route callback is an asynchronous function that takes the request and response objects as parameters.
- Line 66 - 74: Checks if the required fields (`title`, `author`, `publishYear`) are present in the request body. If not, it sends a 400 Bad Request response with a message.
- Line 76: Extracts the `id` parameter from the request's URL using `request.params`.
- Line 77: Uses the `Book` model's `findByIdAndUpdate` method to update the book with the specified `id` using the data from the request body.
- Line 79 - 81: Checks if a book with the specified `id` exists. If not, it sends a 404 Not Found response with a message indicating that the book was not found.
- Line 83: If the update is successful, it sends a 200 OK response with a message indicating that the book was updated successfully.
- Line 85 - 88: If there's an error during the process (e.g., database connection issue), it logs the error, sends a 500 Internal Server Error response, and includes an error message in the response.
- Line 92: Defines a route for handling HTTP DELETE requests with a dynamic parameter `:id`. The route callback is an asynchronous function that takes the request and response objects as parameters.
- Line 94: Extracts the `id` parameter from the request's URL using `request.params`.
- Line 96: Uses the `Book` model's `findByIdAndDelete` method to delete the book with the specified id from the database.
- Line 98 - 100: Checks if a book with the specified `id` exists. If not, it sends a 404 Not Found response with a message indicating that the book was not found.
- Line 102: If the deletion is successful, it sends a 200 OK response with a message indicating that the book was deleted successfully.
- Line 104 - 107: If there's an error during the process (e.g., database connection issue), it logs the error, sends a 500 Internal Server Error response, and includes an error message in the response.
- Line 109: Exports the defined router to be used in other parts of the application.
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
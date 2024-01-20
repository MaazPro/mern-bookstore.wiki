- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
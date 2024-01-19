- Line 1: Exports a constant named PORT with the value 5555.
- Line 3: Exports a constant named mongoDBURL with a MongoDB connection string.
  - mongoDBURL Constant:
    - The string includes the username (root), password (AsB9kH6mYuhNOKlv), and the MongoDB cluster address (book-store-mern.ifvegdb.mongodb.net).
    - It also includes options for write operations and majority write concern.

```javascript
1 export const PORT = 5555;
2 // export const mongoDBURL = 'mongodb+srv://root:AsB9kH6mYuhNOKlv@book-store-mern.ifvegdb.mongodb.net/books-collection?retryWrites=true&w=majority';
3 export const mongoDBURL = 'mongodb+srv://root:AsB9kH6mYuhNOKlv@book-store-mern.ifvegdb.mongodb.net/?retryWrites=true&w=majority';
```
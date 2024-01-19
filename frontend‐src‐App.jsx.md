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
1 import { Routes, Route } from "react-router-dom"
2 import Home from './pages/Home';
3 import CreateBook from './pages/CreateBooks';
4 import ShowBook from './pages/ShowBook';
5 import EditBook from './pages/EditBook';
6 import DeleteBook from './pages/DeleteBook';
7
8 const App = () => {
9  return (
10   <Routes>
11      <Route path="/" element={<Home />} />
12      <Route path="/books/create" element={<CreateBook />} />
13      <Route path="/books/details/:id" element={<ShowBook />} />
14      <Route path="/books/edit/:id" element={<EditBook />} />
15      <Route path="/books/delete/:id" element={<DeleteBook />} />
16   </Routes>
17  )
18 }
19
20 export default App
```
- Line 1: Imports useEffect and useState from "react" for managing side effects and state in functional components.
- Line 2: Imports the "axios" library for making HTTP requests.
- Line 3: Import `Spinner` for displaying a loading indicator.
- Line 4: Imports `Link` from "react-router-dom" for creating navigation links.
- Line 5 - 7: Imports icons (AiOutlineEdit, BsInfoCircle, MdOutlineAddBox, MdOutlineDelete) from popular icon libraries (React Icons) for visual elements.
- Line 8 - 9: Imports `BooksTable` and `BooksCard` components for displaying books in different layouts.
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
1 import { useEffect, useState } from 'react';
2 import axios from 'axios';
3 import Spinner from '../components/Spinner';
4 import { Link } from 'react-router-dom';
5 import { AiOutlineEdit } from 'react-icons/ai';
6 import { BsInfoCircle } from 'react-icons/bs';
7 import { MdOutlineAddBox, MdOutlineDelete } from 'react-icons/md';
8 import BooksTable from '../components/home/BooksTable';
9 import BooksCard from '../components/home/BooksCard';
10
11 const Home = () => {
12  const [books, setBooks] = useState([]);
13  const [loading, setLoading] = useState(false);
14  const [showType, setShowType] = useState('table');
15
16  useEffect(() => {
17    setLoading(true);
18    axios
19      .get('https://mern-bookstore-ten.vercel.app/books/') 
20      .then((response) => {
21        setBooks(response.data.data);
22        setLoading(false);
23      })
24      .catch((error) => {
25        console.log(error);
26        setLoading(false);
27      }); 
28  }, []);
29
30  return (
31    <div className='p-4'>
32      <div className='flex justify-center items-center gap-x-4'>
33          <button className='bg-sky-300 hover:bg-sky-600 px-4 py-1 34 rounded-lg'
35           onClick={()=> setShowType('table')} >
36            Table
37          </button>
38          <button className='bg-sky-300 hover:bg-sky-600 px-4 py-1 39 rounded-lg'
40           onClick={()=> setShowType('card')} >
41            Card
42          </button>
43      </div>
44      <div className='flex justify-center items-center'>
45        <h1>Book List</h1>
46        <Link to={'/books/create'}>
47          <MdOutlineAddBox className= "txt-sky-800 text-4xl" />
48        </Link>
49      </div>
50      {loading ? (
51        <Spinner />
52      ) : showType === 'table' ? (
53        <BooksTable books={books} />
54      ) : (
55        <BooksCard books={books} />
56      )}
57    </div>
58  );
59 };
60
61 export default Home;
```
- Line 1: Imports useEffect and useState from "react" for managing side effects and state in functional components.
- Line 2: Imports the "axios" library for making HTTP requests.
- Line 3: Import `Spinner` for displaying a loading indicator.
- Line 4: Imports `Link` from "react-router-dom" for creating navigation links.
- Line 5 - 7: Imports icons (AiOutlineEdit, BsInfoCircle, MdOutlineAddBox, MdOutlineDelete) from popular icon libraries (React Icons) for visual elements.
- Line 8 - 9: Imports `BooksTable` and `BooksCard` components for displaying books in different layouts.
- Line 11: Defines a functional component named Home.
- Line 12: `books`: Uses `useState` to initialize a state variable for storing an array of books.
- Line 13: `loading`: Uses `useState` to manage the loading state, indicating whether data is being fetched.
- Line 14:`showType`: Uses `useState` to manage the type of view to display (initially set to 'table').
- Line 16: Uses `useEffect` to perform side effects, specifically data fetching.
- Line 17: Sets the loading state to `true` before making the HTTP request.
- Line 18 - 19: Uses the "axios" library to make a GET request to the specified endpoint (`https://mern-bookstore-ten.vercel.app/books/`).
- Line 21: On a successful response, updates the books state with the received data.
- Line 22: Updates the loading state to false after data retrieval.
- Line 24 - 25: Logs errors to the console if there's an issue with the request.
- Line 26: Updates the loading state to false in case of an error.
- Line 28: An empty dependency array (`[]`) in the `useEffect` ensures that the effect runs only once when the component mounts.
- Line 31: Renders a `div` element with the class name 'p-4', serving as a container for the component's content.
- Line 33 - 40: Displays two buttons ('Table' and 'Card') for toggling between different views. Buttons have background colors, hover effects, padding, and rounded corners. Uses `onClick` handlers to set the `showType` state to 'table' or 'card' when the corresponding button is clicked.
- Line 43: Includes a heading 'Book List' and a link/button for adding a new book.
- Line 44: The add button uses a link (<Link>) to navigate to the '/books/create' route
- Line 45: The button includes an icon (`MdOutlineAddBox`) with specified styling.
- Line 48 - 54: Uses a ternary operator to conditionally render a `Spinner` component when the `loading` state is `true`. Conditionally renders either a `BooksTable` or a `BooksCard` component based on the `showType` state. The components receive the books array as a prop. Applies Tailwind CSS classes for styling, such as padding, flex alignment, background colors, and text sizes.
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
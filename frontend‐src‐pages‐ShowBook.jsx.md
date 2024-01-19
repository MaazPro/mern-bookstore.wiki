- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
1 import { useEffect, useState } from "react"
2 import axios from "axios";
3 import { useParams } from "react-router-dom";
4 import BackButton from "../components/BackButton";
5 import Spinner from "../components/Spinner";
6
7 const ShowBook = () => {
8  const [book, setBook] = useState({});
9  const [loading, setLoading] = useState(false);
10  const { id } = useParams();
11
12  useEffect(() => {
13    setLoading(true);
14    axios
15      .get(`https://mern-bookstore-ten.vercel.app/books/${id}`) 
16      .then((response) => {
17        setBook(response.data);
18        setLoading(false);
19      })
20      .catch((error) => {
21        console.log(error);
22        setLoading(false);
23      });
24  }, []);
25  return (
26    <div className='p-4'>
27      <BackButton />
28      <h1 className='text-3xl my-4'>Show Book</h1>
29      {loading ? (
30        <Spinner />
31      ) : (
32        <div className='flex flex-col border-2 border-sky-400 rounded-xl w-fit p-4'>
33          <div className='my-4'>
34            <span className='text-xl mr-4 text-gray-500'>Id</span>
35            <span>{book._id}</span>
36          </div>
37          <div className='my-4'>
38            <span className='text-xl mr-4 text-gray-500'>Title</span>
39            <span>{book.title}</span>
40          </div>
41          <div className='my-4'>
42            <span className='text-xl mr-4 text-gray-500'>Author</span>
43            <span>{book.author}</span>
44          </div>
45          <div className='my-4'>
46            <span className='text-xl mr-4 text-gray-500'>Publish Year</span>
47            <span>{book.publishYear}</span>
48          </div>
49          <div className='my-4'>
50            <span className='text-xl mr-4 text-gray-500'>Create Time</span>
51            <span>{new Date(book.createdAt).toString()}</span>
52          </div>
53          <div className='my-4'>
54            <span className='text-xl mr-4 text-gray-500'>Last Update Time</span>
55            <span>{new Date(book.updatedAt).toString()}</span>
56          </div>
57        </div>
58      )}
59    </div>
60  )
61 }
62
63 export default ShowBook
```
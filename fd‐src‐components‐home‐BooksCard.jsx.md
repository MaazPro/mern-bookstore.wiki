- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
1 import { Link } from 'react-router-dom';
2 import { PiBookOpenTextLight } from 'react-icons/pi';
3 import { BiUserCircle } from 'react-icons/bi';
4 import { AiOutlineEdit } from 'react-icons/ai';
5 import { BsInfoCircle } from 'react-icons/bs';
6 import { MdOutlineDelete } from 'react-icons/md';
7 import BookSingleCard from './BookSingleCard';
8
9 const BooksCard = ({ books }) => {
10  return (
11    <div className='grid sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4'>
12      {books.map((item) => (
13        <BookSingleCard key={item._id} book={item} />
14      ))}
15    </div>
16  );
17 };
18
19 export default BooksCard;
```
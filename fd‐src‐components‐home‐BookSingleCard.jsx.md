- Line 1: Imports the `Link` component from the 'react-router-dom' library, which is used for creating navigation links in React applications.
- Line 2: Imports the `PiBookOpenTextLight` component from the 'react-icons/pi' library, representing an icon related to books.
- Line 3: Imports the `BiUserCircle` and `BiShow` components from the 'react-icons/bi' library, representing icons related to user circles and showing content, respectively.
- Line 4:Imports the `AiOutlineEdit` component from the 'react-icons/ai' library, representing an icon for editing.
- Line 5:Imports the `BsInfoCircle` component from the 'react-icons/bs' library, representing an icon for information or details.
- Line 6:Imports the `MdOutlineDelete` component from the 'react-icons/md' library, representing an icon for deletion.
- Line 7:Imports the `useState` hook from the 'react' library, allowing the use of state in functional components.
- Line 8: Imports the `BookModal` component from a local file named 'BookModal'. 
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
3 import { BiUserCircle, BiShow } from 'react-icons/bi';
4 import { AiOutlineEdit } from 'react-icons/ai';
5 import { BsInfoCircle } from 'react-icons/bs';
6 import { MdOutlineDelete } from 'react-icons/md';
7 import { useState } from 'react';
8 import BookModal from './BookModal';
9
10 const BookSingleCard = ({ book }) => {
11  const [showModal, setShowModal] = useState(false);
12
13  return (
14    <div className='border-2 border-gray-500 rounded-lg px-4 py-2 m-4 relative hover:shadow-xl'>
15      <h2 className='absolute top-1 right-2 px-4 py-1 bg-red-300 rounded-lg'>
16        {book.publishYear}
17      </h2>
18      <h4 className='my-2 text-gray-500'>{book._id}</h4>
19      <div className='flex justify-start items-center gap-x-2'>
20        <PiBookOpenTextLight className='text-red-300 text-2xl' />
21        <h2 className='my-1'>{book.title}</h2>
22      </div>
23      <div className='flex justify-start items-center gap-x-2'>
24        <BiUserCircle className='text-red-300 text-2xl' />
25        <h2 className='my-1'>{book.author}</h2>
26      </div>
27      <div className='flex justify-between items-center gap-x-2 mt-4 p-4'>
28        <BiShow
29          className='text-3xl text-blue-800 hover:text-black cursor-pointer'
30          onClick={() => setShowModal(true)}
31        />
32        <Link to={`/books/details/${book._id}`}>
33          <BsInfoCircle className='text-2xl text-green-800 hover:text-black' />
34        </Link>
35        <Link to={`/books/edit/${book._id}`}>
36          <AiOutlineEdit className='text-2xl text-yellow-600 hover:text-black' />
37        </Link>
38        <Link to={`/books/delete/${book._id}`}>
39          <MdOutlineDelete className='text-2xl text-red-600 hover:text-black' />
40        </Link>
41      </div>
42      {showModal && (
43        <BookModal book={book} onClose={() => setShowModal(false)} />
44      )}
45    </div>
46  );
47 };
48
49 export default BookSingleCard;
```
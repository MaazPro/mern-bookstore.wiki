- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
1 import { AiOutlineClose } from 'react-icons/ai';
2 import { PiBookOpenTextLight } from 'react-icons/pi';
3 import { BiUserCircle } from 'react-icons/bi';
4
5 const BookModal = ({ book, onClose }) => {
6  return (
7    <div
8      className='fixed bg-black bg-opacity-60 top-0 left-0 right-0 bottom-0 z-50 flex justify-center items-center'
9      onClick={onClose}
10    >
11      <div
12        onClick={(event) => event.stopPropagation()}
13        className='w-[600px] max-w-full h-[400px] bg-white rounded-xl p-4 flex flex-col relative'
14      >
15        <AiOutlineClose
16          className='right-6 top-6 text-3xl text-red-600 cursor-pointer'
17          onClick={onClose}
18        />
19        <h2 className='w-fit px-6 py-1 bg-red-300 rounded-lg'>
20          {book.publishYear}
21        </h2>
22        <h4 className='my-2 text-gray-500'>{book._id}</h4>
23        <div className='flex justify-start items-center gap-x-2'>
24          <PiBookOpenTextLight className='text-red-300 text-2xl' />
25          <h2 className='my-1'>{book.title}</h2>
26        </div>
27        <div className='flex justify-start items-center gap-x-2'>
28          <BiUserCircle className='text-red-300 text-2xl' />
29          <h2 className='my-1'>{book.author}</h2>
30        </div>
31        <p className='mt-4'>Anything You want to show</p>
32        <p className='my-2'>
33
34        </p>
35      </div>
36    </div>
37  );
38 };
39
40 export default BookModal;
```
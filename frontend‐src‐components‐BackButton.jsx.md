- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
2 import { BsArrowLeft } from 'react-icons/bs';
3
4const BackButton = ({ destination = '/' }) => {
5  return (
6    <div className='flex'>
7      <Link
8        to={destination}
9        className='bg-sky-800 text-white px-4 py-1 rounded-lg w-fit'
10      >
11        <BsArrowLeft className='text-2xl' />
12      </Link>
13    </div>
14  );
15 };
16
17 export default BackButton;
```
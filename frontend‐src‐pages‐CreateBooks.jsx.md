- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
1 import { useState } from 'react';
2 import BackButton from '../components/BackButton';
3 import Spinner from '../components/Spinner';
4 import axios from 'axios';
5 import { useNavigate } from 'react-router-dom';
6 import {enqueueSnackbar, useSnackbar}  from 'notistack';
7
8 const CreateBooks = () => {
9  const [title, setTitle] = useState('');
10  const [author, setAuthor] = useState('');
11  const [publishYear, setPublishYear] = useState('');
12  const [loading, setLoading] = useState(false);
13  const navigate = useNavigate();
14  const { enqueueSnackbar } = useSnackbar();
15
16  const handleSaveBook = () => {
17    const data = {
18      title,
19      author,
20      publishYear,
21    };
22    setLoading(true);
23    axios
24      .post('https://mern-bookstore-ten.vercel.app/books/', data)
25      .then(() => {
26        setLoading(false);
27        enqueueSnackbar('Book Created successfully', { variant: 'success' });
28        navigate('/');
29      })
30      .catch((error) => {
31        setLoading(false);
32        alert('An error happened. Please Chack console');
33        enqueueSnackbar('Error', { variant: 'error' });
34        console.log(error);
35      });
36  };
37
38  return (
39    <div className='p-4'>
40      <BackButton />
41      <h1 className='text-3xl my-4'>Create Book</h1>
42      {loading ? <Spinner /> : ''}
43      <div className='flex flex-col border-2 border-sky-400 rounded-xl w-[600px] p-4 mx-auto'>
44        <div className='my-4'>
45          <label className='text-xl mr-4 text-gray-500'>Title</label>
46          <input
47            type='text'
48            value={title}
49            onChange={(e) => setTitle(e.target.value)}
50            className='border-2 border-gray-500 px-4 py-2 w-full'
51          />
52        </div>
53        <div className='my-4'>
54          <label className='text-xl mr-4 text-gray-500'>Author</label>
55          <input
56            type='text'
57            value={author}
58            onChange={(e) => setAuthor(e.target.value)}
59            className='border-2 border-gray-500 px-4 py-2  w-full '
60          />
61        </div>
62       <div className='my-4'>
63          <label className='text-xl mr-4 text-gray-500'>Publish Year</label>
64          <input
65            type='number'
66            value={publishYear}
67            onChange={(e) => setPublishYear(e.target.value)}
68            className='border-2 border-gray-500 px-4 py-2  w-full '
69          />
70        </div>
71        <button className='p-2 bg-sky-300 m-8' onClick={handleSaveBook}>
72          Save
73        </button>
74      </div>
75    </div>
76  );
77 }
78
79 export default CreateBooks
```
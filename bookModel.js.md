- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
1 import mongoose from "mongoose";
2
3 const bookSchema = mongoose.Schema(
4    {
5        title: {
6            type: String,
7            required: true, 
8        },
9        author: {
10            type: String,
11            required: true,
12        },
13        publishYear: {
14            type: Number,
15            required: true,
16        },
17    },
18    {
19        timestamps: true,
20    }
21 );
22
23 export const Book = mongoose.model('Cat', bookSchema);
```
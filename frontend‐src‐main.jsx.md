- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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
1 import ReactDOM from "react-dom/client";
2 import App from "./App.jsx";
3 import "./index.css";
4 import { BrowserRouter } from "react-router-dom";
5 import { SnackbarProvider } from "notistack";
6
7 ReactDOM.createRoot(document.getElementById("root")).render(
8  <BrowserRouter>
9    <SnackbarProvider>
10      <App />
11    </SnackbarProvider>
12  </BrowserRouter>
13 );
```
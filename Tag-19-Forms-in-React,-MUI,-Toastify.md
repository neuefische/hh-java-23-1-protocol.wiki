<h1>Form Komponenten in React</h1>
React bietet folgende Komponenten zum erfassen von Benutzereingaben
* [<input>](https://react.dev/reference/react-dom/components/input)
* [<select>](https://react.dev/reference/react-dom/components/select)
* [<textarea>](https://react.dev/reference/react-dom/components/textarea)



<h3 a=[React docs](https://legacy.reactjs.org/docs/forms.html)>


<h1>MUI</h1>
### [MUI](https://mui.com/material-ui/getting-started/overview/)
# Die Report Funktion bei MUI solltet lieber nicht benutzt werden 
* [Snackbar](https://mui.com/material-ui/react-snackbar/)

<h1>React-Toastify</h1>

Wenn Backend aus, wie kann die Fehlermeldung angezeigt werden? 
* [MUI im Feedback Snackbar](https://mui.com/material-ui/react-snackbar)
* [React-Toastify: ](https://www.npmjs.com/package/react-toastify)https://www.npmjs.com/package/react-toastify
* npm i react-toastify 
import React from 'react';

  import { ToastContainer, toast } from 'react-toastify';
  import 'react-toastify/dist/ReactToastify.css';
  
  function App(){
    const notify = () => toast("Wow so easy!");

    return (
      <div>
        <button onClick={notify}>Notify!</button>
        <ToastContainer />
      </div>
    );
  }

* In Axios:
.catch((error) => {
   toast.error("Unknown Error, try again later! " + error.response.statusText, {autoClose: 10000})
})

* [GitHub Docs:](https://fkhadra.github.io/react-toastify/introduction/)
Position, Type, Theme, Options
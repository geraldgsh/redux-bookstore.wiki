## Introduction
Your project structure and basic dependencies are now ready. Great! Now, it is time to initialize the Redux actions, reducers and store. Additionally, we'll also define empty React components. Remember to separate presentation and container components.

This time, we'll add two container components (those which connect with the Redux store): `BooksList` and `BooksForm`
and two presentational components: `App` and `Book`.

## Requirements

### 1. Prepare the directory structure
##### Create a `components` directory in the `src` folder for all the presentational components.
##### Create a `containers` directory in the `src` folder for all the container components.
##### Create a `actions` directory with the `index.js` file where you'll define all the Redux actions.
##### Create a `reducers` directory with two files: `books.js` and `index.js`. The former will store the functions responsible for actions on Books, and the latter should combine all the reducers into one. For now, it will only combine the `books.js` reducer.
##### Documentation: [Combine Reducers](https://redux.js.org/recipes/structuring-reducers/using-combinereducers)

```
redux-bookstore
├── README.md
├── node_modules
├── package.json
├── .gitignore
├── public
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
└── src
    ├── App.js
    ├── index.js
    ├── actions
        └── index.js
    ├── components
        ├── Books.js
        └── CategoryFilter.js
    ├── containers
        ├── Booklist.js
        └── BookForm.js
    ├── reducers
        ├── books.js
        ├── filtert.js
        └── book.js
```


### 2. Implement the **App** component

##### It should only wrap `BooksList` and `BooksForm` in a `div` selector and display it.

```js
./src/App.js

import React from 'react';
import Booklist from 'Booklist';
import BookForm from 'BookForm';
import './App.css';

function App() {
  return (
    <div className="App">
      <Booklist />
      <BookForm />
    </div>
  );
}

export default App;

```
##### Attach this component to render the function in the main `index.js` file.

```js
./src/index.js

import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './components/App';

ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);
```

### 3. Implement the **BooksList** component
##### It should display the books as an html table.
##### Each row should contain Book ID, title and category.
##### It should connect to the Redux store and fetch the books from the state.

```js
src/components/BookList.js

import React from 'react';
import { connect } from 'react-redux';
import PropTypes from 'prop-types';
import Book from './Books';

const BookList = ({ books }) => (
  <table>
    <thead>
      <tr>
        <th>Book ID</th>
      </tr>
      <tr>
        <th>Title</th>
      </tr>
      <tr>
        <th>Category</th>
      </tr>
    </thead>
    <tbody>
      {books.map(book => (
        <Book book={book} key={book.id} />
      ))}
    </tbody>
  </table>
);

BookList.propTypes = {
  books: PropTypes.instanceOf(Array).isRequired,
};

function mapStateToProps(state) {
  return {
    books: state.books,
  };
}

export default connect(mapStateToProps)(BookList);
```

### 4. Implement the **Book** component
##### It should accept a book object as a prop.
##### It should represent a single row in the Books table.

```js
src/components/Books.js

import React from 'react';
import PropTypes from 'prop-types';

const Books = ({ book }) => (
  <tr key={book.id}>
    <td>{book.id}</td>
    <td>{book.title}</td>
    <td>{book.category}</td>
  </tr>
);

Books.propTypes = {
  book: PropTypes.shape({
    id: PropTypes.number,
    title: PropTypes.string,
    category: PropTypes.string,
  }).isRequired,
};

export default Books;
```

### 5. Implement the **BooksForm** component
##### It should render a very simple form for adding books. The form should contain a book title input, a select box with categories and a submit button.
##### Define a constant with a collection containing the book categories: `["Action", "Biography", "History", "Horror", "Kids", "Learning", "Sci-Fi"]`.

```js
src/components/BooksForm.js

import React from 'react';

const categories = [
  'Action',
  'Biography',
  'History',
  'Horror',
  'Kids',
  'Learning',
  'Sci-Fi',
];

const BooksForm = () => (
  <form>
    <h2>Title</h2>
    <input name="title" type="text" />
    <h2>Category</h2>
    <select name="category">
      {categories.map(category => (
        <option key={category}>{category}</option>
      ))}
    </select>
    <button type="submit">Submit</button>
  </form>
);

export default BooksForm;
```

### 6. Define the Redux actions and reducers
##### Implement the `books.js` reducer with `CREATE_BOOK` and `REMOVE_BOOK` actions. Remember, your state can not be mutated!

```js
src/reducers/books.js 

import { CREATE_BOOK, REMOVE_BOOK } from '../actions/index';

const bookReducer = (state = [], action) => {
  switch (action.type) {
    case CREATE_BOOK:
      return [...state, action.id];
    case REMOVE_BOOK:
      return state.filter(book => book.id !== parseInt(action.id, 2));
    default:
      return state;
  }
};

export default bookReducer;
```

##### Define the `CREATE_BOOK` and `REMOVE_BOOK` actions in `actions/index.js`. They should accept a `book` object as an argument.

```js
src/actions/index.js

const CREATE_BOOK = 'CREATE_BOOK';
const REMOVE_BOOK = 'REMOVE_BOOK';

const createBook = book => ({
  type: CREATE_BOOK,
  book,
});

const removeBook = book => ({
  type: REMOVE_BOOK,
  book,
});

export {
  CREATE_BOOK, REMOVE_BOOK, createBook, removeBook,
};
```

### 7. Initialize the Redux store
##### Create the initial state object in `src/index.js`. It may contain just a few books with different titles and categories.
##### Each book in the initial state should have a unique ID. However, we'll cheat here and implement that functionality by using the `Math.random` function.
##### Render the `<App/>` component wrapped in `<Provider>` and pass the store down to the components.

```js
src/index.js 

import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import { createStore } from 'redux';
import './index.css';
import * as serviceWorker from './serviceWorker';

import rootReducer from './reducers/books';
import App from './App';

const initialState = {
  books: [
    {
      id: Math.floor(Math.random() * 100),
      title: 'Angels and Demons',
      category: 'Action',
    },
    {
      id: Math.floor(Math.random() * 100),
      title: 'Angel',
      category: 'Horror',
    },
    {
      id: Math.floor(Math.random() * 100),
      title: 'Buffy The Vampire Slayer',
      category: 'Sci-Fi',
    },
  ],
};

const store = createStore(rootReducer, initialState);

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root'),
);

// If you want your app to work offline and load faster, you can change
// unregister() to register() below. Note this comes with some pitfalls.
// Learn more about service workers: https://bit.ly/CRA-PWA
serviceWorker.unregister();
```

Congratulations! Your bookstore manager should display some books in the table which are stored in the Redux store. Moreover, there is a form where the user might add another book to the store. Making that form functional is the goal of the next Milestone.

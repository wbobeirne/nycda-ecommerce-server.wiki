Now that you've seen [how the API works](api) and how to build a [fetch client](fetch-client) you'll want to use Redux to power your React app's data. This is a brief overview of all the things we'll cover in class.

## Hooking Up Redux to React

First we'll need to use the [`react-redux` module](https://github.com/reactjs/react-redux) to help out here. Much like `react-router-dom`, `react-redux` provides is with some functionality to enhance our components with additional props. We'll start off by adding the [`<Provider>` component](https://github.com/reactjs/react-redux/blob/master/docs/api.md#provider-store) at the top of our `App.jsx` component, like the `<BrowserRouter>`:

```jsx
// src/App.jsx
import { Provider } from "react-redux";
import { createStore } from "redux";
import reducers from "./reducers";

const store = createStore(reducers);

class App extends React.Component {
  render() {
    return (
      <Provider store={store}>
        <BrowserRouter>
          {/* ... */}
        </BrowserRouter>
      </Provider>
    );
  }
}
```

This outer component causes our component tree to re-render when the store changes. It also allows us to use the second and last piece of functionality `react-redux` provides, the [`connect(Component, mapStateToProps, mapDispatchToProps)`](https://github.com/reactjs/react-redux/blob/master/docs/api.md#connectmapstatetoprops-mapdispatchtoprops-mergeprops-options) function:

```js
// src/pages/Page.jsx
import { connect } from "redux-thunk";
import { sendMessage } from "actions/messages";
import { logout } from "actions/users";

class Page extends React.Component {
  /* ... */
}

Page.propTypes = {
  // Redux State
  user: PropTypes.shape(/* ... */),
  userSettings: PropTypes.shape(/* ... */),
  messages: PropTypes.arrayOf(/* ... */),
  // Action Dispatchers
  sendMessage: PropTypes.func.isRequired,
  logout: PropTypes.func.isRequired,
};

function mapStateToProps(state, props) {
  return {
    user: state.user.user,
    userSettings: state.user.settings,
    messages: state.messages.messages,
  };
}

export default connect(Page, mapStateToProps, {
  sendMessage,
  logout,
});
```
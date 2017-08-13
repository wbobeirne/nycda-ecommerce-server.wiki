Now that you've seen [how the API works](api) and how to build a [fetch client](fetch-client) you'll want to use Redux to power your React app's data. This is a brief overview of all the things we'll cover in class.

## Hooking Up Redux to React

### The `<Provider>` Component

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

### The `connect()` function

This outer component causes our component tree to re-render when the store changes. It also allows us to use the second and last piece of functionality `react-redux` provides, the [`connect(Component, mapStateToProps, [mapDispatchToProps])`](https://github.com/reactjs/react-redux/blob/master/docs/api.md#connectmapstatetoprops-mapdispatchtoprops-mergeprops-options) function:

```js
// src/pages/Page.jsx
import { connect } from "redux-thunk";

class Page extends React.Component {
  /* ... */
}

Page.propTypes = {
  // Redux State
  user: PropTypes.shape(/* ... */),
  userSettings: PropTypes.shape(/* ... */),
  messages: PropTypes.arrayOf(/* ... */),
};

function mapStateToProps(state, props) {
  return {
    user: state.user.user,
    userSettings: state.user.settings,
    messages: state.messages.messages,
  };
}

export default connect(Page, mapStateToProps);
```

We can also map action creators to become prop functions on the component as well. This is especially handy since we don't have to dispatch, it will map dispatch to the action creator functions, so that you don't have to do `store.dispatch(actionCreator())`, just `this.props.actionCreator()`. We do so by _either_ passing it a function like `mapStateToProps` that gets the `dispatch` function, and returns an object of props, _or_ even shorter, we can just pass it an object of action creators and have it do that for us.

```js
import { sendMessage } from "actions/messages";
import { logout } from "actions/users";

// Component...

Page.propTypes = {
  // Redux State
  /* ... */

  // Action Dispatchers
  sendMessage: PropTypes.func.isRequired,
  logout: PropTypes.func.isRequired,
};

export default connect(Page, mapStateToProps, {
  sendMessage,
  logout,
});
```

Now this component can call `this.props.sendMessage("Message", this.props.user)` and be updated as soon as the message send action is finished running.



## Async Actions (API Calls)

We've talked about using Redux action creators for doing things like sending messages, logging users in, fetching data etc. but there's a big problem: Action creators need to by synchronous by default. You call it, it returns an action object, that's it.
# Downloading Packages

`npm install --save redux;`
`npm install --save react-redux;'

# Creating Store and Provider
## In App.js
```javascript
import React from 'react';
import {Provider} from 'react-redux';
import {createStore} from 'redux';

function App() {
let store = createStore(() = {});
return (
    <Provider store={store}>
        (...)
    </Provider>
);
}
```

# Creating Reducers
## In components/reducers/CardReducer.js
```javascript
const INITIAL_STATE = {
    name: '',
    description: '',
}

export default (state = INITIAL_STATE, action) => {
    switch(action.type) {
        default:
            return state;
    }
}
```
## In components/reducers/index.js
```javascript
import {combineReducers} from 'redux';
import CardReducer from './CardReducer';

export default combineReducers({
    card: CardReducer
});
```

# Creating Actions

## In components/actions/CardActions.js

```javascript
export const nameChanged = text => {
    return {
        type: 'name_changed',
        payload: text
    };
};

export const descriptionChanged = text => {
    return {
        type: 'description_changed',
        payload: text
    }
}
```

# Wiring it up

## in components/First.js

```javascript
import {connect} from 'react-redux';
import {nameChanged, descriptionChanged} from '../actions/CardActions';

const First = props => {
    const handleNameChanged = e => {
        props.nameChanged(e.target.value);
    }

    return(
        <input
         type="text"
         placeholder="Full Name"
         value={props.name}
         onChange={handleNameChanged.bind(this)}
        />
    );
}

const mapStateToProps = state => {
    return {
        name: state.card.name,
        description: state.card.description
    };
};

export default connect(mapStateToProps, {nameChanged, descripitionChanged})(First);
```
### Testing Simple React Component
enzyme exposes a shallow method that take the React Component as argument.
We also need to construct the props and pass to the React Component for it to render

```javascript
const props = {
    name = 'MyName'
};
const wrapper = shallow(<InsertToolbar {...props} />);
```

### Testing Connected React Components
we have use 'redux-mock-store' to mock the redux store.

```javascript
const mockStore = configureMockStore();
const store = mockStore({
      user: {}
    });
    const wrapper = mount(
      <Provider store={store}>
        <StudentBirthDateDetails />
      </Provider>,
      { context: { store } }
    );

```

After the component has been mounted, the wrapper instance can now be used to access elements.

```javascript
const button = wrapper.find('.buttonClassName');
expect(button).to.have.lengthOf(1);
```

Elements can also be accessed with their html name 
```javascript
const button = wrapper.find('button');
expect(button).to.have.lengthOf(1);
```

or id
```javascript
const button = wrapper.find('#buttonId');
expect(button).to.have.lengthOf(1);
```

After the component is mounted, the props can be modified. This would cause the component to 
go through componentWillUpdate and componentDidUpdate

```javascript
wrapper.setProps({name: 'NewName');
```

To click on a intractable element
```javascript
wrapper.find('button').simulate('click');
```

Or to simulate a key press
```javascript
wrapper.find('button').simulate('keyDown', { keyCode: 40 });
```

### Useful Links:
https://airbnb.io/enzyme/

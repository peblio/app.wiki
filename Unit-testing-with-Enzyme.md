### Testing Simple React Component
enzyme exposes a shallow method that take the React Component as argument.
We also need to construct the props and pass to the React Component for it to render

```javascript
const props = {
    name = 'MyName'
};
const wrapper = shallow(<InsertToolbar {...props} />);
```

After the component has been mounted, the wrapper instance can now be used to access elements.

```javascript
const button = wrapper.find('.buttonClassName');
expect(toolbarContainer).to.have.lengthOf(1);
```


### Useful Links:

### Testing Simple React Component
enzyme exposes a shallow method that take the React Component as argument.
We also need to construct the props and pass to the React Component for it to render

`
const props = {
    name = 'MyName'
};
const wrapper = shallow(<InsertToolbar {...props} />);
`


### Useful Links:

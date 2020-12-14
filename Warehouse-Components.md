The warehouse component is a container component that has a category selector and a search bar in its first row.

The state of this component is made by:
* value (string)
* searchedComponentValue (string)
* categories (Array)

The **componentDidMount** is the function that does the API call to get the categories of the components for the category filter.
```javascript
async componentDidMount() {
    const categories = await getCategories();
    const categoriesNamed = []
    categories.data.forEach(element => {
        categoriesNamed.push(element.name)
    });
    this.setState({ categories: categoriesNamed })
}
```
The **shouldComponentUpdate** function is a react life cycle component function that depending on a condition renders the component, by this means that since there is no change in the searchedComponentValue the components should be the same.
```javascript
async shouldComponentUpdate(nextProps, nextState) {
    if(nextState.searchedComponentValue !== this.state.searchedComponentValue) return;
    const components = await getComponentsSuffix(this.state.searchedComponentValue);
    this.props.loadComponents(components.data);
}
```
The **getOptions** method returns the selection filter that is in the first row of the component with categories as options.
```javascript
getOptions();
```
The **resolveFilter** method returns the singleComponent(s) that are inside a specific category of component (section), by default the 'All' category just get all the components.

Documentation for singleComponent is here: [Single Component](https://github.com/RoBorregos/roborregos-almacen/wiki/Single-Component)
```javascript
resolveFilter(section);
```
The **handleComponentSearch** method handles the state change when the search bar content is changed by the user.
```javascript
handleComponentSearch(e) {
    this.setState({ searchedComponentValue: e.target.value })
}
```
The **handleChange** method handles the state change when the section option is changed by the user.
```javascript
handleChange(e) {
    this.setState({ value: e.target.value });
}
```

The Redux method keeps a track of the components that are being loaded in the API call and then they are also in a global state, thanks to the redux properties.
```javascript
const mapStateToProps = (state) => {
    return {
        components: state.components
    }
}
const mapDispatchToProps = (dispatch) => {
    return {
        loadComponents: (components) => { dispatch(loadComponents(components)) }
    }
}

export default connect(mapStateToProps, mapDispatchToProps)(WarehouseComponents);
```
The warehouse page is the most functional section, it shows the components to the user to select them.

The first method is component life cycle componentDidMount on which the components are fetch by the API call.
```javascript
async componentDidMount(){
    if(this.props.components === undefined || Object.entries(this.props.components).length === 0){
        const components = await getComponents();
        this.props.loadComponents(components.data);
    }
}
```

The render calls two children components Header and Warehouse components.

* Documentation for WarehouseHeader is here: [Warehouse Header](https://github.com/RoBorregos/roborregos-almacen/wiki/Warehouse-Header)
* Documentation for WarehouseComponents is here: [Warehouse Components](https://github.com/RoBorregos/roborregos-almacen/wiki/Warehouse-Components)

```javascript
render() {
    return(
        <div className = "warehouse_contanier">
            <WarehouseHeader />
            <WarehouseComponents />
        </div>
    );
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

export default connect(mapStateToProps, mapDispatchToProps)(Warehouse);
```
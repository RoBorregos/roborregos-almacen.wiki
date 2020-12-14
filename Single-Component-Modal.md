The Single Component Modal is a modal to handle the selection of the corresponding component to the selection cart.

Its state is composed by:
* **quantity** (number)
* **reserveButtonState** (boolean)

The **tryRequire** is a method to get the image of a component, if there is no image then a placeholder is returned.

```javascript
tryRequire(img_path) {
  try {
      return img_path;
  } catch (err) {
      return placeholder;
  }
}
```

The **handleIncrement** method increments the quantity selected for the component if it is less or equal to the stock.
```javascript
handleIncrement();
```

The **handleDecrement** method decrements the quantity selected for a components if it is greater than zero.
```javascript
handleDecrement();
```

The button to reserve the component is false by default, the enable depends over the selection of a quantity greater than zero.
```javascript
reserveDisabledButton();
```

Returns the quantity of the same component that is already in the cart, in case this is not true then return zero.
```javascript
getAlreadyInCart()
```

The **Redux** methods, to keep the track of the added items to the selection cart in the global state, also when adding to cart, there should be dispatching the parameter to do the API call.

```javascript
const mapStateToProps = (state) => {
    return {
        addedItems: state.addedItems
    }
}
const mapDispatchToProps = (dispatch) => {
    return {
        addToCart: (key, id, quantity, section) => { dispatch(addToCart(key, id, quantity, section)) }
    }
}

export default connect(mapStateToProps, mapDispatchToProps)(SingleComponentModal);
```
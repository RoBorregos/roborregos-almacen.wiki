A single component is in a row that is shown in Warehouse Components, it is an individual instance of a component miniature showing its picture and name. When clicking a Single Component a modal to put the component in the cart is displayed.

As the state of the component we have:
* show (boolean)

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
The **componentDidMount** is a react component life cycle method that does a task when the component has been mounted into the DOM. In this case we set componentKey, component, and section as its props respective values.
```javascript
componentDidMount() {
  this.componentKey = this.props.componentKey;
  this.component = this.props.component;
  this.section = this.props.section;
}
```

The **handleShow** and **handleClose** methods set the state to change the visibility of the modal respectively.
```javascript
handleShow() {
  this.setState({ show: true })
}

handleClose() {
  this.setState({ show: false })
}
```

There is a modal inside the render of this react component, the documentation of SingleComponentModal is here: [Single Component Modal](https://github.com/RoBorregos/roborregos-almacen/wiki/Single-Component-Modal)
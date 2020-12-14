Returning modal is a children component of the profile page. Its main function is to return the components, since the button to open the modal is in the return components tab.

It has the main attributes as memberID and user_index_returned that are inherited from the profile parent component.
```javascript
this.memberID = props.memberID;
this.user_index_returned = props.user_index_returned;
```

user_components are the active components that can be shown in the modal to be returned. If there are not components it is set as an empty array.
```javascript
this.user_components = (
    this.active_user_index === -1? 
    [] : 
    ActiveComponents.reservations[this.active_user_index].activeComponents
);
```

The state is defined as some attributes:
* **showQR** (boolean)
* **idQR** (string)
* **user_index_returned** (number)
* **disabledButton** (boolean)
* **show** (boolean)
* **components** (Array<{componentID:String, quantity: number}>)

Checks if we have reached the max quantity that we can return in a single component, returns a boolean value.
```javascript
checkComponentLimit(index);
```
Sets the active components in local storage.
```javascript
setLocalStorage(components);
```
Set the new active components list for the user.
```javascript
setJsonActiveComponents(nextComponents);
```
React component life cycle method, which reviews if the user_index_returned has changed, means that the user now has returned components so the index should be updated.
```javascript
componentDidUpdate(prevProps);
```
Gets active components locally stored to check limit of returning.
```javascript
getLocalStoredComponents();
```

Returns current date "in dd/mm/yyyy" format.
```javascript
getCurrentDate();
```
Handle a quantity increment in the state of a specific active component.
```javascript
handleIncrement(index);
```
Handle a quantity decrement in the state of active component.
```javascript
handleDecrement(index);
```
In case of closing the modal, set state to hidden and store components as they were initially.
```javascript
handleClose();
```
The method that updates the components that are shown in the returning modal.
```javascript
handleModalList();
```
Set the state of the modal and store the user active components.
```javascript
handleShow();
```
Loads all components in an array of rows, on which each row is an active component.
```javascript
loadReserved();
```
In case that our user has no components or has not ever made a reservation, we have to throw a message, in other case show the reserved components table.
```javascript
checkComponents();
```
Selects all the components as a max quantity and return them.
```javascript
selectAllAndReturn();
```
This method works when the user clicks the button in the modal to return the components, at the end the modal closes, if user has not made any a return of component then push a new object to generate a new user index in the JSON.
```javascript
returnComponents();
```
Redux method to keep a track of the cart modal content, since there can be done any reservation of the selection cart modal inside the profile page.
```javascript
const mapStateToProps = (state) => {
    return { 
        addedItems: state.addedItems
    }
}

export default connect(mapStateToProps, null)(ReturningModal)
```
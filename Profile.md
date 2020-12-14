The profile section is the feature of the Warehouse that shows to the user a record of its reservations with details and the components that are currently held by the current user.
It is basically defined in three parts:
* A tab 'Returned' shows the components that have already been returned by the user.
* A tab 'History' shows the components that have been reserved by the user, including quantity, date, and name of the component.
* The first tab also includes a button 'Return components' that allows a user to return the components that it is currently using.

The react component **'profile'** has a state which is composed of two main elements:
* **returned_user_index**:
    Is the index that recognizes the user between the returned components JSON.
* **returnedComponents**:
    This are the components that are going to be returned.

In case that there the user has not ever made a return of any component then will have an user_index_returned equal to '-1'.
```javascript
this.returned_components = (this.user_index_returned === -1? [] : this.getReturnedComponents());
```
Methods inside the component:

In case that the user has made reservations this function will return an array of objects in which the objects are the components that have been returned.

```javascript
getReturnedComponents();
```

Structure of the returned components array.
```javascript
{
    componentID: string;
    quantity: number;
    dateReturned: string;
}[]
```
When the user clicks the button to return components inside the **react modal component** to return them, the action is going to be taken by this method.
The function ends setting the state of the component in its two main attributes.
```javascript
handleChangeReturned();
```

loadReservations returns a react-bootstrap table format that has three columns per row as:
* **date**
* **componentID**
* **quantity**

```javascript
loadReservations();
```

On the other hand, loadReturnedComponentsTable returns also a react-bootstrap style table, having as the previous one three columns per row:
* **dateReturned**
* **componentID**
* **quantity**

```javascript
loadReturnedComponentsTable();
```

In both previous methods if there is not a reservation or the user has never returned components, the respective index should be equal to '-1', meaning that there is no data to display.
```javascript
/** Special case for reservations tab */
return ( 
     <div className='rows-container'>
         <h3>You have not done any reservations</h3>
     </div>
);

/** Special case for returned components tab */
return ( 
    <div className='rows-container'>
        <h3>You have not returned any component</h3>
    </div>
);
``` 
**Redux** method to keep a track of the cart modal content, since there can be done any reservation of the selection cart modal inside the profile page.
```javascript
const mapStateToProps = (state) => {
    return {
        addedItems: state.addedItems
    }
}

export default connect(mapStateToProps, null)(Profile);
```

Profile react component has a children component that acts as a returning component modal.
Its documentation it is here: [Returning Component Modal](https://github.com/RoBorregos/roborregos-almacen/wiki/Returning-modal)

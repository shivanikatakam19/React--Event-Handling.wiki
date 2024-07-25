List rendering - displaying a list of items dynamically(array of data)

1. Using the map() Method:

* iterate over an array of data

2. Unique Keys for List Items:

* When rendering lists, React requires each list item to have a unique "key" prop. Keys help React identify which items have changed, been added, or removed

Examples:

const users = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
  { id: 3, name: 'Charlie' }
];

function UserList() {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

export default UserList;


----> iterate over a complex lists

const products = [
  { id: 1, name: 'Laptop', price: 1000, address:{
country:'india',
postalCode:'509211' },
  { id: 2, name: 'Smartphone', price: 500, address:{
country:'india',
postalCode:'082888' },
  { id: 3, name: 'Tablet', price: 300, address:{
country:'india',
postalCode:'209221' }
];

function ProductList() {
  return (
    <div>
      {products.map(product => (
        <div key={product.id}>
          <div>{product.name}</div>
          <p>Price: ${product.price}</p>
          <p>Address:{product.address.country}{product.address.postalCode}
        </div>
      ))}
    </div>
  );
}

export default ProductList;

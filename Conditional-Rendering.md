Displaying code based on some condition is called conditional rendering

1. using if statement:

function Greeting(props) {
  if (props. isLoggedIn) {
    return <h6>Welcome back!</h6>;
  } else {
    return <h6>Please sign in.</h6>;
  }
}

2. using ternary operators
function Greeting(props) {
  return props. isLoggedIn? <h6>Welcome back!</h6> : <h6>Please sign in.</h6>;
}

3. using logical 'AND' operator
{isLoggedIn && <h6>Welcome back!</h6>}
the above line will display only if isLoggedIn is true.

4. using 'Switch' Statements:
function UserGreeting(props) {
  switch (props. userRole) {
    case 'admin':
      return <h1>Welcome, Admin!</h1>;
    case 'user':
      return <h1>Welcome, User!</h1>;
    default:
      return <h1>Welcome, Guest!</h1>;
  }
}

5. using Conditional Rendering in JSX:
function UserProfile(props) {
  return (
    <div>
      {props. isLoggedIn ? (
        <h1>Welcome, {props.username}!</h1>
      ) : (
        <h1>Please log in.</h1>
      )}
    </div>
  );
}

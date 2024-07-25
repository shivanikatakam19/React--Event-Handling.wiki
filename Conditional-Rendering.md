Displaying code based on some condition is called conditional rendering

1. using if statement:

 function Greeting(props) {<br>
 if (props. isLoggedIn) { <br>
  return <span>Welcome back!</span>;<br>
 } else {<br>
   return <span>Please sign in.</span>;<br>
 }<br>
 }

2. using ternary operators<br>> 
function Greeting(props) {<br>
  return props. isLoggedIn? <span>Welcome back!</span> : <span>Please sign in.</span>;<br>
}

3. using logical 'AND' operator<br>
{isLoggedIn && <span>Welcome back!</span>}
the above line will display only if isLoggedIn is true.

4. using 'Switch' Statements:<br>
function UserGreeting(props) {<br>
  switch (props. userRole) {<br>
    case 'admin':<br>
      return <span>Welcome, Admin!</span>;<br>
    case 'user':<br>
      return <span>Welcome, User!</span>;<br>
    default:<br>
      return <span>Welcome, Guest!</span>;<br>
  }<br>
}

5. using Conditional Rendering in JSX:<br>
function UserProfile(props) {<br>
  return (<br>
    <div><br>
      {props. isLoggedIn ? (<br>
        <span>Welcome, {props.username}!</span><br>
      ) : (<br>
        <span>Please log in.</span><br>
      )}<br>
    </div><br>
  );<br>
}

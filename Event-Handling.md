Welcome to the React--Event-Handling wiki!

With JSX you pass a function as the event handler, rather than a string.
<button onClick={activateLasers}>
  Activate Lasers
</button>

Binding is important in the class component to set the new state

constructor(){
   super()
   this.handleClick = this.handleClick.bind(this)
}

there is no need for binding in the functional component

passing arguments into the methods:

<button onClick={(e) => this. deleteRow(id, e)}>Delete Row</button>
<button onClick={this.deleteRow.bind(this, id)}>Delete Row</button>

The above two lines are equivalent , and use arrow functions
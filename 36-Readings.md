Context 36

Context allows you to pass data through the component tree without having to pass props manually at every level

Context allows you to make data accessible to many nested components but should be used sparingly because it makes re usability decrease.

the way context works is by creating a context file that contains the context you want, and then importing it in the parent file where you want to wrap something with context.

wrap the component with a provider tag and then wherever in the tree you need to use context you use a consumer tag and a context {
<p>{context,property}</p>}

and wal-la you have context.

hooks:
const [property, updateFunction] = useState(initial property value from state)

this gives you access to a property and a function that can alter it.
inside the parentheses is the initial value of the property from the state. I don't think you have to have an initial state and I think if you don't provide one it will simply render a blank string.

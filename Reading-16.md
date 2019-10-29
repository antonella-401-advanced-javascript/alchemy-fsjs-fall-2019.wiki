# React
React is a JavaScript library and JSX is a syntax extension to JavaScript. JSX looks the following way: 
`const element = <h1>Hello, world!</h1>;`. After compilation, JSX expressions become regular JavaScript function calls and evaluate to JavaScript objects.
## Embedding Expressions in JSX
`const name = 'Josh Perez';/n const element = <h1>Hello, {name}</h1>;\nReactDOM.render(element,document.getElementById('root'));`
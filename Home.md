# Welcome to the react-semantic-practice wiki!
## 170108
project was added semantic-ui-react module using [semantic-ui's usage](http://react.semantic-ui.com/usage)
> $ npm install --save semantic-ui-react

> $ npm install semantic-ui-css --save

> $ npm install semantic-ui --save-dev

# React + Semantic-UI + Babel Loader(for ES2015)
I was copied directory for github initializing. than occurred error as like:
> "Module build failed: SyntaxError: Unexpected token (5:16)"

I don't know that why occur a error suddenly. But i know a reason. it is necessary a babel loader for es2015.
I used a react-hot moudle already. So i fixed as like:
([reference](http://stackoverflow.com/questions/33460420/babel-loader-jsx-syntaxerror-unexpected-token))

webpack.config.js
````
  module: {
    loaders: [{
      test: /\.(js|jsx)$/,
      loaders: [
        'react-hot',
        'babel?presets[]=es2015&presets[]=react&presets[]=stage-1'
      ],
      exclude: /node_modules/,
      include: path.join(__dirname, 'src'),
    },
    ]
  }
````

# React-Router
I wanted to add to react-router as like [this](https://www.tutorialspoint.com/reactjs/reactjs_router.htm)
But it is not clearly description. I try to explain that only one default export allowed per module. So we need to create a files per export default class.

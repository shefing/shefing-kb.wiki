#React /*and basic addition*/
[[images/promise.png]]
##Plugins

###[Webpack](http://webpack.github.io/docs/)

webpack takes all the file of your project and combine them into a single page called bundel.js,

to running the webpack in your project run in the command line:

`webpack -p`    

###[babel](https://babeljs.io/)

compiling your ES6 code into ES5 - that is recognized by the browser.


## init react project with webpack and bable

We cloned a boilerplate project from github:

`git clone https://github.com/StephenGrider/ReduxSimpleStarter.git` 

## function based components vs. class based component
### There is two ways to configure a component in react:

1.Function based component: you just have to create a function that the return value of this function is what that will be rendered by react for example:

       const MyFunctionComponent=(props)=>{
             return(<div>Hello World</div>);
        }

2.Class based component: you have to create a class that will extends from React.Component,
the class must have a render function that will return the elements to render to the DOM.

(You can destruct Ract.Component from react by doing this (ES6 syntax):

`import React,{Component} from 'react';`)

for example:

       class MyClassComponent extends React.Component{`
           render(){
            return(<div>Hello World</div>);
        }
   }

### So when should we use class based component and function based component?
If you need to access to the component state you must use a class based component because that function based component doesn't have a state otherwise use the function based component it's preferable.

####initial Components: ![](http://busypeoples.github.io/img/lifecycle_init.png)

componentWillMount is called before the render method is executed. It is important to note that setting the state in this phase will not trigger a re-rendering.

As soon as the render method has been executed the componentDidMount function is called. The DOM can be accessed in this method, enabling to define DOM manipulations or data fetching operations. Any DOM interactions should always happen in this phase not inside the render method.
####state change: ![](http://busypeoples.github.io/img/lifecycle_state.png)

shouldComponentUpdate is always called before the render method and enables to define if a re-rendering is needed or can be skipped. Obviously this method is never called on initial rendering. A boolean value must be returned.

 
#### controlled component

A value of the input that every time truck to the state.

### react-router


- Index-router
- Navigate with params.
- Link

The primary way to allow users to navigate around your application. <Link> will render a fully accessible anchor tag with the proper href. Link get param to="/" that contain the href.

- animation
- [Heroku](https://www.heroku.com/)

- bind(this).

#redux

- What it is?....
[[images/react-redux.png]]
- react-redux the connect.
- reducers: *state *The manage of the state by using ActionCreator * The root source
- container vs. component
- action creator, binding action creator.
- redux-form, add: valid, navigate back
- middleWare.
- Promise
- Working with API
- Axios
- Loading
- redux-thunk
- reselect
- youtube
- Google map
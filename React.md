#React /*and basic addition*/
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

(You can destruct React.Component from react by doing this (ES6 syntax):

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

### React Router
React apps are SPA that means that we doesn't really navigate to other pages, it's always the same page, but the component's changes.
We have a problem with that: the URL doesn't match to the content, we want that the URL will always reflect the content of our page.
To deal with that we will use the React Router - that keeps your UI in sync with the URL.
React Router updates the react components shown on the screen depending on the URL.

### How Does It Works?
[[images/react-router2.png]]

How To Use It?
The Components that we'll use:
* Router- for wraping all of the routes we are going to define.
* Route- Each route will be configured as a <Route> component. The <Route> component will take two properties: path and component. When a path matches the path given to the <Route> component, it will return the component specified.
* Link- for navigating between pages we will use the <Link> component and we will pass him the path via the to prop.
* IndexRoute- when we want to define the first component to be rendered we will use <IndexRoute> instead of a <simple> Route component.


       import React, { Component } from 'react'
       import { Router, Route, Link, IndexRoute, browserHistory } from 'react-router'
           class App extends Component {
             render() {
                return (
                   <Router history={browserHistory}>
                      <IndexRoute  component={Emails}/>
                      <Route path='/' component={Home} />
                      <Route path='/address' component={Address} />
                  </Router>
                      )
              }
          }



- Navigate with params.
- Link

The primary way to allow users to navigate around your application. <Link> will render a fully accessible anchor tag with the proper href. Link get param to="/" that contain the href.

- animation
- [Heroku](https://www.heroku.com/)

- bind(this).

#redux

##What it is?....


[[images/react-redux.png]]
- react-redux the connect.
- reducers: *state *The manage of the state by using ActionCreator * The root source
- container vs. component
container is a new type of component in redux,

The container is connect to redux by using 'react-redux'
The component is every component that doesn't need to use the state by redux.

implement:

    import {connect} from 'react-redux'
    mapStateToProps(state){ return props}
    mapDispatchToProps(dispatch){return bindActionCreator(ActionCreator),dispatch}
    export default connect(mapStateToProps,mapDispatchToProp)(containerName)

## action creator, binding action creator.

Action creator is an function that all what they doing is to return an object that have two things:
 - type: ACTION_NAME
 - payload: some data....
The function return an action that automatically sent to all the reducers. in the reducer we doe's switch on all the types of the action and return some piece of the state. so the state transmitted to react container and refresh the data with the new data. 

  


- redux-form, add: valid, navigate back
- middleWare.
# Redux promise middleware
The purpose of this middleware is to handle asynchronous actions like fetching data from a remote server etc...

### How to use it?

To use the promise middleware you have to import it like this:

`import ReduxPromise from 'redux-promise;`

Then you need to apply this middleware when creating the store:

`const createStoreWithMiddleware = applyMiddleware(promise)(createStore);`

### How does it works?

I think that this picture speaks more then words...

[[images/promise.png]]
- Working with API
- Axios
- Loading
- redux-thunk
- reselect
- youtube
- Google map
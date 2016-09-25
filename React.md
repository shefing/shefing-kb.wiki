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

##initial Components: ![](http://busypeoples.github.io/img/lifecycle_init.png)

componentWillMount is called before the render method is executed. It is important to note that setting the state in this phase will not trigger a re-rendering.

As soon as the render method has been executed the componentDidMount function is called. The DOM can be accessed in this method, enabling to define DOM manipulations or data fetching operations. Any DOM interactions should always happen in this phase not inside the render method.
####state change: ![](http://busypeoples.github.io/img/lifecycle_state.png)

shouldComponentUpdate is always called before the render method and enables to define if a re-rendering is needed or can be skipped. Obviously this method is never called on initial rendering. A boolean value must be returned.

 
## controlled component

A value of the input that every time truck to the state.

## React Router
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

* params- when we want to navigate with paramaters what's means that we can specify a single object in a list of persons, blogs etc.. we just have to declare in the path props: `path='/address:paramName'` and then we can access it as `this.props.params.paramName`.


    import React, { Component } from 'react'
    import { Router, Route, Link, IndexRoute, browserHistory } from 'react-router'
    class App extends Component {
      render() {
        return (
          <Router history={browserHistory}>
            <Route path='/' component={Home} />
            <Route path='/address' component={Address} />
            <Route path='/address:id' component={Address} />
          </Router>
        )
      }
    }
## Link

The primary way to allow users to navigate around your application. <Link> will render a fully accessible anchor tag with the proper href. Link get param to="/" that contain the href.


##function.bind(this)

When you pass a callback function as an event handler and the callback references `this` - `this` will have an incorrect context.

So, for handling this problem - whenever you pass off an event handler you must bind the context with the function `bind(this)` that will assure you that you are using the right context.
For example:

   lass PostsShow extends Component{
        onDeleteClick(){ ... });
        render(){
            return(<button onClick={this.onDeleteClick.bind(this)}/>);
        }
   }

- animation
- [Heroku](https://www.heroku.com/)

#redux

##What it is?....

[[images/react-redux.png]]
- react-redux the connect.
- reducers: *state *The manage of the state by using ActionCreator * The root source

## container vs. component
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

  [[images/ActionCreator.png]]
###Bind action creator

To use the function in container (Component) you need to bind its.

Binding by using the unction:

    mapDispatchToProp(dispatch){
      return BindActionCreator({ActionNameProp:ActionNameInTheReducer},dispatch);
    } 

You must import the BindActionCreator function:

    import {BindActionCreator} from 'redux'

And map the function mapDispatchToProp to the connecting after the function mapStateToProp (or null).


## redux-form

The best way to manage your form state in Redux.
form work with submit, we want to submit data to post to the source or etc...
The form get some fields to keep truck of them. and can validation them and send them as props.

###How to use redux-form?

First you need to install the package from npm:

    npm install --save redux-form

in the reducer/index.js add:

    import {reducer as fromReducer} from 'redux-form'

in the rootReduce just add:

    form: formReducer


in the Component that you want to use the form:

     import {reduxForm} from 'redux-form'

and export the redux-form:

    export default reduxForm({
    form: 'someName',
    fields:['  ','  ','  '],
    validation -> optional if you have validation
    },{mapStateToProp (or null)},{ActionCreatorName(opt)})(componentName)});

###use form in the component:

Now you can use <form> </form> and inside put input tag type text or else to handle the fields.
and connect them to the field like this: 
* In the render before the return:

    const {feilds:{...fieldsName},handleSubmit}=this.props;
 
* In input tag just write {...fieldName} 
* Create a submit button and on the form tag write:

     onSubmit={handleSubmit(this.onSubmit.bind(this))}

* Open OnSubmit function that send to the ActionCreator
* In the actionCreator just do post with the new props- the fields from the form.

###additional
###valid, navigate back



# middleWare

One of the more interesting concepts in Redux is you can include custom middleware functions to the dispatch method of your store before they moved to reducer.

You can manipulation the actions, path them, stop and etc...

It's looks some like: 

[[images/middleWare.png]]

## Redux promise middleware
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

## Axios

Promise based HTTP client for the browser and node.js
this is the way to connect to server and get or post or else data with server.

To use it:
First import the library from npm

    npm install axios

In the project fix the url with API_KEY it's look some likes:

    root_url=`http://.../../...?appid=${API_KEY}`

the request:

####get:

    request=axios.get(root_url)

####post:

    request=axios.post(root_url,props)

You can try HTTP with [postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop) check the HTTP actions. 


sarahm [11:15 AM]  
## Redux Thunk-
Redux Thunk is a middleware that is used to handle async action creators.
The purpose of redux thunk is to give us direct control over the dispatch method.
Vanilla redux expects us to return an action which is a plain java script object ,Redux thunk on the other hand enables one other return type: A plain java script function. The first argument of this function will be the dispatch method.

How Does It Works?

When we return a function from an action creator - redux thunk which is a middleware, see that it is a function and not a plain action and immediatly invoke the function with the dispatch method, time passes and once the request resolves with the data, we then finally call the dispatch method with our action that we want to send off.

[[images/Redux_Thunk.png]]

For Example:

   import axios from 'axios';
   
   export function fetchUsers(){
   const request=axios.get(URL);

   return (dispatch)=>{
       request.then(({data})=>{
        dispatch({type:'FETCH_PROFILES',payload:data})
       });
     };
   }
- reselect
- youtube
- Google map
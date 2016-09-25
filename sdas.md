## Redux Thunk-
Redux Thunk is a middleware that is used to handle async action creators.
The purpose of redux thunk is to give us direct control over the dispatch method.
Vanilla redux expects us to return an action which is a plain java script object ,Redux thunk on the other hand enables one other return type: A plain java script function. The first argument of this function will be the dispatch method.

How Does It Works?

When we return a function from an action creator - redux thunk which is a middleware, see that it is a function and not a plain action and immediatly invoke the function with the dispatch method, time passes and once the request resolves with the data, we then finally call the dispatch method with our action that we want to send off.

[[images/Redux_Thunk]]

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

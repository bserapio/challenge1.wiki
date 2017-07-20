# ## Client Side Todo

### Bugs
* There are a big Bug in client side on UserComponent. The bug makes that the form send twice and produce an error. This is fixed in my personal computer, but as we discuss , I can't upload the patch.


###Inprovements

* Delete files that don't need it. For example in **services** folder there are some files that are not necessary. At the begining I try to split the endpoints in different files but at the end is easy to let all in one place ( there are few api calls)

```
users.js
clientMeta.js
client.js
shared/request.js
```

* Show correctly the errors when comes from server. At the moment only show an error and first error if come for sequelize. I need to correct this at the same time that in server side.

* We're using AXIOS as async library. I've an interceptor to  capture 401 errors. Maybe is a good idea to control all the http errors here and use redux to populate the state.

* Session management is stored in localstorage, and control there if the user is or not authenticated. This works with axios interceptor and log out the user when have 401

* In actions, remove dispatch funtions and put the dispatch in the functions that need it 
```
export function loginUser(credentials) {
    return dispatch => {
        connectService.login(credentials).then(
            res => {
                localStorage.setItem('user', JSON.stringify(res.data));
                dispatch(loginSuccess(res.data));
                configureStore.history.push('/clients');
            },
            loginError => {
                dispatch(loginFail(loginError));
            }
        );
    };
}

export function loginFail(loginError) {
    return {type: types.LOGIN_FAIL, payload: {loginError}};
}


```
the second function is not necessary and can be removed and put the dispatch in the first one. this approach is good when the same dipatch can be used in different places.




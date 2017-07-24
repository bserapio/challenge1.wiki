# ## Client Side Todo

### Bugs
- [x] There are a big Bug in client side on UserComponent. The bug makes that the form send twice and produce an error. This is fixed in my personal computer, but as we discuss , I can't upload the patch.


### Inprovements
- [x] Create routes for each boolean. Will be easy to check if the user have permission
- [x] Remove flags buttons when the user does not have correct grants
- [x] Delete files that don't need it. For example in **services** folder there are some files that are not necessary. At the begining I try to split the endpoints in different files but at the end is easy to let all in one place ( there are few api calls)

```
users.js
clientMeta.js
client.js
shared/request.js
```

- [ ] Show correctly the errors when comes from server. At the moment only show an error and first error if come for sequelize. I need to correct this at the same time that in server side.

- [x] We're using AXIOS as async library. I've an interceptor to  capture 401 errors. Maybe is a good idea to control all the http errors here and use redux to populate the state.

- [x] Session management is stored in localstorage, and control there if the user is or not authenticated. This works with axios interceptor and log out the user when have 401

- [ ] In actions, remove dispatch funtions and put the dispatch in the functions that need it 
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

- [x] Try to applicate DRY thechniques. For example in containers/home and  containers/client there are the same code
```
const stringOrder = (a, b) => {
    {
        const nameA = a.username.toUpperCase();
        const nameB = b.username.toUpperCase();


        if (nameA < nameB) {
            return -1;
        } else if (nameA > nameB) {
            return 1;
        }
        return 0;
    }
};
```
This function must be moved to a utils.js file o similar , then will be accesible when imported and if it need to modify, only will be changed in one place.

- [ ] Use the same to way access to props functions. Change  
```
this.props.actions.updateClient  
```
To 
```
const {actions} = this.props;
actions.updateClient  

```
In some places are called using first method other the second. Second method are considered as best practices

- [ ] Create this two method and fix it to fix issues with eslint
```
COMPONENT.propTypes = {
  
};

static defaultProps = {
        searchFilter: null,
        clients: [],
    };
```
- [x] Client Component is quite huge. I think that is possible to reduce the complexity of the component make the updates in components and after pass the result to the one function that will "store the results"

**Component**
```
    handleSelectLanguageChange = value => {
        this.props.onLanguageUpdateChange(value);
    };
    handleSelectTypeChange = value => {
        this.props.onTypeUpdateChange(value);
    };

    handleSelectUserChange = value => {
        this.props.onUserUpdate(value);
    };
    handleUpdateExpire = value => {
        this.props.OnUdateExpire(value.format('YYYY-MM-DD'));
    }
```

**Container**
```

    handleUpateUserChange = value => {
        const {editedRecord} = this.state;
        editedRecord.ClientMetum.user_id = value;
        this.setState({editedRecord});
    }
    handleSelectUpdateLanguageChange = value => {
        const {editedRecord} = this.state;
        editedRecord.lang = value;
        this.setState({editedRecord});
    };
    handleSelectUpdateTypeChange = value => {
        const {editedRecord} = this.state;
        editedRecord.type = value;
        this.setState({editedRecord});
    };
    handleUdateExpire = value => {
        const {editedRecord} = this.state;
        editedRecord.expireDate = value;
        this.setState({editedRecord});
    }
```
Here there are a example. A Good option is store the result in component and then call only a one function that store the element in the state.

- [ ] try to fix speed problems on render "Show all" with more than 2k rows


 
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



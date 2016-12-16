# TreeLookup Code
* treeLookup.js File
     
# TreeLookup API Documentation
An instance of TreeLookup can be used to fetch the child nodes of the node at a particular path. It performs this lookup asynchronously and exposes the functionality through 2 similar methods.

### 1. getChildrenAsCallback(path, cb)
         * path type: String The path to the node to fetch.
         * cb type: Function The function to be called after the lookup is completed.
The callback should accept err type: Error and nodes type: Array as parameters.

***

### 2. getChildrenAsPromise(path)
        * path type: String The path to the node to fetch.
 The returned Promise should resolve with a nodes type: Array parameter and reject with an err type: Error parameter.

## Example

     var lookup = new TreeLookup();
     lookup.getChildrenAsCallback('/', function (err, nodesFromCb) {
        lookup.getChildrenAsPromise('/' + nodesFromCb[0])
           .then(function (nodesFromPromise) {
               console.log(nodesFromPromise);
            });
      });



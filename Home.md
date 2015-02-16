Web Giraffe provides the facilities needed to build a concurrent WebWorker data processing system in the browser.  The system contains three major components: a client library to be used by the UI/Document code, a supervisor responsible for managing data processors life cycles, and workers which actually process the data.

# Basic Usage

## Client
Client code needs to include the file `${web-giraffe}/lib/web-giraffe.js`.  The files `${web-giraffe}/lib/web-giraffe-supervisor.js` and `${web-giraffe}/lib/web-giraffe-worker.js` needs to be located relative to the script `web-giraffe.js` script.  TOOD: This should probably be configurable; if you have a use case open an issue.
```javascript
    var client = web_giraffe();
    var promisedResult = client.feed([0,1,2,3,4,5]);
    promisedResult.then( function( result ){
        document.findElementById('test').innerHTML = JSON.stringify( result )
    });
```
## Worker
Your `web-giraffe-worker.js` file should contain a function `perform_work_on` taking the data elements to be processed as a parameter.  For example, the following could be prepended to the worker file to calculate the factorial of the inputs:

```javascript
    function factorial( n ){
       if( n <= 1 ){ return 1; }
       return factorial( n - 1 ) * n;
    }
    function perform_work_on( element ){
       return factorial( element );
    }
```
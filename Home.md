Web Giraffe provides the facilities needed to build a concurrent WebWorker data processing system in the browser.  The system contains three major components: a client library to be used by the UI/Document code, a supervisor responsible for managing data processors life cycles, and workers which actually process the data.

# Usage

## Client
Client code needs to include the file ${web-giraffe}/lib/web-giraffe.js.  The files ${web-giraffe}/lib/web-giraffe-supervisor.js and ${web-giraffe}/lib/web-giraffe-worker.js needs to be located relative to the script web-giraffe.js script.  TOOD: This should probably be configurable; if you have a use case open an issue.
    var client = web_giraffe();
    var promisedResult = client.feed([0,1,2,3,4,5]);
    promisedResult.then( function( result ){
        document.findElementById('test').innerHTML = JSON.stringify( result )
    });

## Worker

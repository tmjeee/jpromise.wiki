# jPromise

jPromis is an academic exercise / tools inspired by [javascript's Promise](http://promisejs.org) to mimic its functionalities for [Java](http://java.com). JDK8 has something similar called [CompletableFuture](https://docs.oracle.com/javase/8/docs/api/index.html?java/util/concurrent/CompletableFuture.html). It allows 
* chaining relieving from callback nightmares.
* shortcut static methods to resolve / reject 
* shortcut static methods to compose all callbacks sequentially
* simple threading, allowing resolution to run on a separate worker thread and then merged result back to main thread

## Syntax
## Promise.All
```java
Promise.all(
  resolution -> { // taskCallback1
    resolution.resolve("one");
  }, 
  resolution -> { // taskCallback2
    resolution.resolve("two");
  }
  resolution -> { // taskCallback3
    resolution.resolve("three");
  }
).done( // trigger execution
  result -> {
    // result will be an array of object aggregation of taskCallback1, taskCallback2 and taskCallback3
    String resultFromTaskCallback1 = (String)(((Object[])result)[0]); 
    String resultFromTaskCallback2 = (String)(((Object[])result)[1]);
    String resultFromTaskCallback3 = (String)(((Object[])result)[2]);
  }, 
  error -> {
    // error is of type Throwable
    error.printStackTrace();
  }
);
```
```promise``` will execute three ```TaskCallback```s in sequential fashion and provide result in an array when done through ```ResultCallback``` and ```ErrorCallback``` respectively in ```done(...)``` method.



## Promise.resolve
```java
Promise.resolve("ok")
.done( // trigger execution
  result->{
    // result will be 'ok'
  }, 
  error->{
    // should not happen, error is of type Throwable
  });
```
Immediately resolve and propagate down the chain. Execution isn't trigger until either ```then(...)``` or ```done(...)```
related methods are executed.


## Promise.reject
```java
Promise.reject(new Exception("testing'))
.done( // trigger execution
  result->{
    // should never happen
  }, 
  error->{
    // error will be the `new Exception("testing")` thrown
    assertEquals(error.getMessage(), "testing");
  });
```
Immediately reject and propagate down the chain. Execution isn't trigger until either ```then(...)``` or ```done(...)``` 
related methods are executed.

## Promise.then
```java
new Promise(resolution->{
  resolution.resolve("one");
}).then( // trigger execution
  result->result+" two",
  error->{
    // handle error
}).then( // trigger execution
  result->result+" three ",
  error->{
    // handle error
}).then( // trigger execution
  result->result+" four", 
  error->{
    // handle error
}).done( // trigger execution
  result->{
    assertEquals(result, "one two three four");
  },
  error->{
    // handle error
  });
```
```then(...)``` and its related counterparts are sequential chaining operations that are executed immediately on 
their respective invocations.


## Promise.thenTransform
```java
new Promise(resolution->{ 
  resolution.resolve("one");
}).thenTransform( // trigger execution
  result->result+" two"
).thenTransform( // trigger execution
  result->result+" three "
).thenTransform( // trigger execution
  result->result+ " four"
).done( // trigger execution
  result->{
    assertEquals(result, "one two three four");
  }, 
  error->{
    // handle error
  }
);
```
```thenTransform(...)``` is a convenience method to ignore the error portion of ```then(...)```, errors if occurred 
will still be propagated down, ignoring further ```then(...)``` or ```done(...)``` and their derivatives, until caught.


## Promise.thenCatch
```java
new Promise(resolution->{
  resolution.resolve("one");
})
// case 1
.thenTransform(             // trigger execution      
  result->result+" two "
)
// case 2
.thenTransform(result->{    // trigger execution
  throw new Exception("testing");
})
// case 3
.thenTransform(             // trigger execution
  result->result+" three "
)
// case 4
.thenCatch(error->{         // trigger execution  
  error.printStackTrace();
})
// case 5
.thenTransform(             // trigger execution
  result->result+" four"
).done(                     // trigger execution
  result->{
    // case 3 was skiped, cause there is an error that wasn't catched
    assertEquals(result, "one two four");
  },
  error->{
    // handle error
  }
);
```
```thenCatch(...)``` is a convenient derivative of ```then(...)``` to ignore result and only handle the error, result 
will still be propagated down to subsequent ```then(...)``` or ```done(...)``` and their derivatives.



## Promise.done
```java
new Promise(resolution->{
  // either do 
  //    resolution.resolve(...) 
  // or
  //    resolution.reject(...)
}).done( 
  result->{
    // when done, deal with result
  }, 
  error->{
    // or handle the error
  }
);
```
```done(...)``` is the construct to terminate chainig, forcing result and error to be handled.

## Promise.doneResolve
```java
new Promise(resolution->{
  // either do 
  //    resolution.resolve(...) 
  // or
  //    resolution.reject(...)
}).doneResolve( 
  result->{
    // when done, deal with result
  }
);
```
```doneResolve(...)``` is the convenient derivative of ```done(...)``` that ignores error and only handle the result.


## Promise.doneReject
```java
new Promise(resolution->{
  // either do 
  //    resolution.resolve(...) 
  // or
  //    resolution.reject(...)
}).doneReject( 
  error->{
    // or handle the error
  }
);
```
```doneReject(...)``` is the convenient derivative of ```done(...)``` that ignores the result and only handle the error.


## Promise.thenPromise (TODO)
```java
new Promise(resolution->{
   ...
}).thenPromise(prevResult, resolution->{
   ...
}).done(
   result->{
      ...
   }, 
   error->{
      ...
   }
);
```


### Future
* **Future objects**: represent the results of asynchronous operations. This is like a promise for a result to arrive in the future.
* `Future` is an API with pattern `Future<Type>`
* `async` keyword is when a function is expected to perform expensive work like API calls
* `await` is to be used in an `async` marked functions.
* Example for old school way:
```dart
// Expensive function could be a function that takes long time to process data and return results.
// Assume this function takes long time to return in real-world
String getExpansiveData() {
  return "I'm expansive data";
}

// This is the asynchronous function that makes the expensive data call and prints the results.
Future<void> makeDataCall() async {
  var data = await getExpansiveData();
  print(data);
}
//----END----//

//Entry point function
void main() {
  makeDataCall();
}
```

* Or the new Future `.then` function to replace both `async` and `await`
```dart
Future<void> runUsingAsyncAwait() async {
  // ...
  var entryPoint = await findEntryPoint();
  var exitCode = await runExecutable(entryPoint, args);
  await flushThenExit(exitCode);
}
/* Into this */
void runUsingFuture() {
  // ...
  findEntryPoint().then((entryPoint) {
    return runExecutable(entryPoint, args);
  }).then(flushThenExit);
}
```

* Another example that return `Future` object is the `HttpRequest` class
```dart
HttpRequest.getString(url).then((String result) {
  print(result);
});
```

* You can use `catchError()` to handle exceptions, it is similar to try-catch
```dart
HttpRequest.getString(url).then((String result) {
  print(result);
}).catchError((e) {
  // Handle or ignore the error.
});
```


### Stream
*  HTML events or sequences of data such as button clicks are delivered using streams
* Listening for button click event example:
```dart
// Add an event handler to a button.
submitButton.onClick.listen((e) {
  // When the button is clicked, it runs this code.
  submitData();
});
```

* Or retrieving a file from a File system
```dart
void main(List<String> arguments) {
  // ...
  FileSystemEntity.isDirectory(searchPath).then((isDir) {
    if (isDir) {
      final startingDir = Directory(searchPath);
      startingDir.list().listen((entity) {
        if (entity is File) {
          searchFile(entity, searchTerms);
        }
      });
    } else {
      searchFile(File(searchPath), searchTerms);
    }
  });
}
```
#Day 1 (9/2)#

Referring to [Flutter Doc](https://docs.flutter.dev/get-started/codelab) to create a Flutter project via Android Studio. The whole Flutter SDK is heavy AF! 

***

### Dart</span>

*Variables*

* `const` is a constant variable, use when there is no changes in a variable
* `var` is a variable
* `int` , `string` variable type

```dart
 var name = "Addam";
 int number = 0;
 Object name = "Addam"; //Not restricted to a single type
```

* `late` variables can be initialised later but it'll produce run time error if no value assigned

```dart
late String description;

void main() {
  description = 'Feijoada!';
  print(description);
}
```

*Functions*
* Named Functions like `enableFlags(bold: true, hidden: false);` starts with `NAME (PARAMS);` no need for `fun`
* If parameter can't be `null`, please assign a default value to it. 
* The `required` notation is used for compulsory params, if the function is called without that param it'll throw error.
```dart
const Scrollbar({Key? key, required Widget child})
```
```dart
String say(String from, String msg,
    [String device = 'carrier pigeon']) {
  var result = '$from says $msg with a $device';
  return result;
}

assert(say('Bob', 'Howdy') ==
    'Bob says Howdy with a carrier pigeon');
```
* You can add the return type at the beginning of the function name like
```dart
String returnAString(String in, String out){
   return '$in with $out';
}
```

*Arithmetic Operators*
* Same as kotlin, but got one more `~/` means divide but return integer as result

*Conditional Extras*
* `var visibility = isPublic ? 'public' : 'private';`
* Or to check for null then assign if true `String playerName(String? name) => name ?? 'Guest';`

*Cascade Notation*
* If we want to make a sequence of operations on the same object like so
```dart
var paint = Paint()
  ..color = Colors.black
  ..strokeCap = StrokeCap.round
  ..strokeWidth = 5.0;
```
*Assert*
* If we want to check a boolean expression, if false it'll disrupt the normal coding process.
```dart
/ Make sure the variable has a non-null value.
assert(text != null);

// Make sure the value is less than 100.
assert(number < 100);

// Make sure this is an https URL.
assert(urlString.startsWith('https'));

// Or show a message if true
assert(urlString.startsWith('https'),
    'URL ($urlString) should start with "https".');
```
* Note that `assert` only runs on debug mode

*Getting object type on RunTime*
* `print('The type of a is ${a.runtimeType}');`
### Dart Class

*Class Declaration*

* `Class NewClass`
```dart
class Employee{
  // Employee does not have a default constructor;
  // you must call super.fromJson(data).
  print('New Class');
}
```
*Class Constructor*
* `class NewClass(param1, param2)`
* Initiating class with constructor will be like:
```dart
class Employee(String name, int age){
  // Employee does not have a default constructor;
  // you must call super.fromJson(data).
  print('New Class');
}

//In main will be like
class main(){
  var emp1 = Employee('Addam', 24);
}
```

* Full sample of class constructor will be like: 
```dart
class Person {
  String? firstName;

  Person.fromJson(Map data) {
    print('in Person');
  }
}

class Employee extends Person {
  // Person does not have a default constructor;
  // you must call super.fromJson(data).
  Employee.fromJson(Map data) : super.fromJson(data) {
    print('in Employee');
  }
}

void main() {
  var employee = Employee.fromJson({});
  print(employee);
  // Prints:
  // in Person
  // in Employee
  // Instance of 'Employee'
}
```

### Dart Methods
* Method patter will be like `$RETURN $NAME ($PARAMS){};`
* Example:
```dart 
String name (String first, String last){
 return `$first $last`;
}
//Or if param is an object
String person(Person student){
 return studen.name;
}
```

### Dart Abstract
* A class that can’t be instantiated in another class. Like Interfaces.
* Any child class that `extends` a parent `abstract` class will need to implement all the abstract methods.
```dart
// This class is declared abstract and thus
// can't be instantiated.
abstract class AbstractContainer {
  // Define constructors, fields, methods...

  void updateChildren(); // Abstract method.
}
```

### Enums
```dart
enum Color { red, green, blue }

var aColor = Color.blue;

switch (aColor) {
  case Color.red:
    print('Red as roses!');
    break;
  case Color.green:
    print('Green as grass!');
    break;
  default: // Without this, you see a WARNING.
    print(aColor); // 'Color.blue'
}
```

### Mixin
* If you want a child class to have 2 different parents, you can mix them first into a Frakenstein class with the `with` keyword.
```dart
class Student{ //Or you can replace class with mixin
 String studentName;
 String studentAge;

 String getStudentDetails(Student student){
  return '$student.studentName $student.studentAge';
 }
}

mixin Score{
 int position;
 int examScore;

 int get studentScore => position + score;
}

class KelasKuning extends Student with Score{}

void main(){
 var origin = new Student()
  ..studentName = 'Addam'
  ..studentAge = '14';

 var p = new KelasKuning()
  ..studentName = 'Addam'
  ..studentAge = 16
  ..position = 1
  ..score = 100;

 print(p.getStudentDetails(origin);
 print(p.studentScore);
}
```
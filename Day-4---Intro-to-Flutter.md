### The main.dart
* All flutter app must have the `main.dart` class. Like manifest or the main thing to run flutter
* In the `main.dart` will contain like
```dart
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
       title: 'Welcome to Flutter',
       home: Scaffold(
         appBar: AppBar(
           title: const Text('Welcome to Flutter'),
         ),
         body:const Center(
           child: RandomWords(), //Uses the Stateful widget at the bottom
         ),
       ),
     );
  }
}
```

### Scaffold
* Implements the basic material design visual layout structure
* This class provides APIs for showing drawers, and bottom sheets.
```dart
class RandomWords extends StatefulWidget {
  const RandomWords({Key? key}) : super(key: key);

  @override
  _RandomWordsState createState() => _RandomWordsState();
}

class _RandomWordsState extends State<RandomWords> {
  final _suggestion = <WordPair>[];
  final _saved = <WordPair>{};
  final _biggerFont = const TextStyle(fontSize: 18);

  @override
  Widget build(BuildContext context){
    return Scaffold(
      appBar: AppBar(
        title: const Text('Startup Name Generator'), //This sets the top title
        actions: [ //Define what action to be taken when an event
          IconButton(
              onPressed: _pushSaved, //On clicked event for the button to run a function
              icon: const Icon(Icons.list), // What icon to use
              tooltip: 'Saved Suggestions', // Simple tooltip on hover
          )
        ],
      ),
      body: _buildSuggestions(), // This is the body content like html body
    );
  }
```

### Widgets
* All u see in Flutter is mostly widgets. All UI are either `Stateful` or `Stateless` widgets.

| Stateless | Stateful |
|-----------|-----------|
|They will be rendered once and will not update themselves, but will only be updated when external data changes|They can be updated during runtime based on user action or data change|
|Like `Text` or `Icon Button`|Like `Checkbox`, `Radio`, `Slider`|
|Just need the `Widget`|Needs the `Widget` and the `State` identify by the `_$Name` to manage the state of the widget|

* Example for `Stateless` widget
```dart
class StatelessScreen extends StatelessWidget {
 @override
 Widget build(BuildContext context) {
   return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text('LogRockets'),
          backgroundColor: Colors.blueGrey[600],
        ),
        backgroundColor: Colors.white,
        body: Container(),
      ),
    );
  }
}
```

* Example of `Stateful` widget
```dart
class StatefulScreen extends StatefulWidget {
  @override
  _StatefulScreenState createState() => _StatefulScreenState();
}
class _StatefulScreenState extends State<StatefulScreen> {
  String title = 'Original title';
  @override
  Widget build(BuildContext context) {
    return Column(children: [
      Text(title),
      RaisedButton(
          child: Text('Click'),
          onPressed: () {
            setState(() { // Got the setState that will update the title
              title = 'Changed title';
            });
          })
    ]);
  }
}
```
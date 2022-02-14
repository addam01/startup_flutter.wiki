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
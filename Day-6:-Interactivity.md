### Stateful vs Stateless
- `Stateful` widgets contains data that can be updated or modified. Each stateful must be its own `class` that extends a `StatefulWidget` class and returns a builder that manages the state usually starts with an underscore `_` name.
- `Stateful` classes must manage its own state independently inside it.
- `Stateless` widgets contains data that are fixed.
- Example of `Stateful` classes
```dart
class FavoriteWidget extends StatefulWidget {
  const FavoriteWidget({super.key});
  @override
  State<FavoriteWidget> createState() => _FavoriteWidgetState();
}

class _FavoriteWidgetState extends State<FavoriteWidget> {
  bool _isFavorited = true; // this is a stateful var
  int _favoriteCount = 41; //this is a stateful var

  // ··· add widget here
}
```

- You can add conditions in all the parameters of the widgets that responds to the stateful variables like:
```dart
void _toggleFavorite() {
  setState(() {
    if (_isFavorited) {
      _favoriteCount -= 1;
      _isFavorited = false;
    } else {
      _favoriteCount += 1;
      _isFavorited = true;
    }
  });
}
Row(
      mainAxisSize: MainAxisSize.min,
      children: [
        Container(
          padding: const EdgeInsets.all(0),
          child: IconButton(
            padding: const EdgeInsets.all(0),
            alignment: Alignment.centerRight,
            icon: (_isFavorited
                ? const Icon(Icons.star)
                : const Icon(Icons.star_border)),
            color: Colors.red[500],
            onPressed: _toggleFavorite, //call function when pressed
          ),
        ),
        SizedBox(
          width: 18,
          child: SizedBox(
            child: Text('$_favoriteCount'),
          ),
        ),
      ],
    );
```

### State Management: Widget Manage own State
- The state `variable` is defined and managed in the Widget itself using `functions` to change the state and update the widget in the `build`
- Example here is that the `SelfStateWidget` class:
	- Returns the state handler of `_SelfStateWidget`
	- Contains an `inputText` String
	- Uses `handleChange` function to change the `inputText` value
	- Has children of `TextField` that observe the `onChanged` value and calls the `handleChange` function
	- Has children `Text` to display the value of `inputText`
```dart
class  SelfStateWidget  extends  StatefulWidget {
	const  SelfStateWidget({Key? key}) : super(key: key);
	@override
	State<StatefulWidget> createState() => _SelfStateWidget();
}

class  _SelfStateWidget  extends  State<SelfStateWidget> {
	String  inputText = '';

	void  handleChange(String  newValue) {
		setState(() {
			inputText = newValue;
		});
	}

	@override
	Widget  build(BuildContext  context) {
		return  Column(
			mainAxisSize: MainAxisSize.min,
			mainAxisAlignment: MainAxisAlignment.center,
			children: [
				Container(
					padding: const  EdgeInsets.all(8),
					child: TextField(
					onChanged: (value) => handleChange(value),
					),
				),
				Container(
					padding: EdgeInsets.all(8),
					child: Text('Text Input : $inputText',
						style: TextStyle(
							fontSize: 18, color: Colors.pink, fontWeight: FontWeight.w600),
					),
				)
			],
		);
	}
}
```

### State Lifecycle
#### 1.  createState()
When building a `StatefulWidget`, it immediately calls `createState()`
```dart
class MyHomePage extends StatefulWidget {
  @override
  _MyHomePageState createState() => new _MyHomePageState();
}
```

#### 2. mounted = true
All widgets have a `bool` `this.mounted` which is `true` when the `buildContext` is assigned. Helpful to use when want to check if the widget is loaded before `setState()`

#### 3. initState()
The first method called when widget is created, it is called only once. API load calling can be placed into here to get and set some variables.

#### 4. didChangeDependencies()
This method is called immediately after `initState()`, it is the first change you have to call `BuildContext.inheritFromWidgetOfExactType`. Which would make this `State` *'listen'* to changes of data from it's parent like network calls. You could use `Provider` package to do the same though.

#### 5. build()
The rendering part of the widget to UI. Requires `@override` and must return a `Widget`

#### 6. didUpdateWidget(Widget oldWidget)
Is called if parent Widget changes and has to rebuild the widget for new data. This method will re-run the `build()`again to rebuild the UI.
```dart
@override
void didUpdateWidget(Widget oldWidget) {
  if (oldWidget.importantProperty != widget.importantProperty) {
    _init();
  }
}
```

#### 7. setState()
Used to notify the framework that the data has changed and widget need to be re-built. `setState()` takes a callback that is **Not Async**.
Example of a function that updates the value:
```dart
void updateProfile(String name){
	setState(() => this.name = name);
}
```

#### 8. deactivate()
Rarely used. Called when `State` is removed from the tree, but might be reinserted before current frame change is finished.

#### 9. dispose()
Called when `State` object is permanently removed. This is where to unsubscribe and cancel all animation, streams, etc.

#### 10. mounted = false

Lifecycle docs taken from [here](https://flutterbyexample.com/lesson/stateful-widget-lifecycle)
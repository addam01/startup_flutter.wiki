### Row, Column and Flex
- Lays out children in a single horizontal or vertical run. Both `Column` and `Row` extend the `Flex` widget.
- `Column` lays out the children widgets into a Vertical column.
- `Row` lays out the children widget into a Horizontal row.
- `Flex` is parent to both Column and Row which lays out the children in a 1-D array based on axis alignment. 
- *Main Axis* is the primary axis of a layout. For `Column` = vertical axis (y),  `Row` = horizontal (x)
- *Cross Axis* is the secondary axis. For `Column` = horizontal axis (x), `Row` = vertical axis (y)
- Sample of Row with axis
```dart
Widget  sample = Row(
	mainAxisSize: MainAxisSize.max, //Width = match_parent
	crossAxisAlignment: CrossAxisAlignment.start, //align start X
	mainAxisAlignment: MainAxisAlignment.center, // align center Y
	children: [
		Expanded(child: Container(color: Colors.amber,)),
		Expanded(child: Container(color: Colors.black)),
		Expanded(child: Container(color: Colors.red), flex: 2)
		],
	);
```

### ListView
- Common scrollable list that contains children. 
- Can either use the default constructor that takes `List<Widget>` or lazy build where children can be infinite using `ListView.builder`
- Example of Default ListView
```dart
Widget  sample = ListView(
	padding: const  EdgeInsets.all(8),
	children: <Widget>[
		Container(
			height: 50,
			color: Colors.amber[600],
			child: const  Center(child: Text('Entry A')),
			),
		Container(
			height: 50,
			color: Colors.amber[500],
			child: const  Center(child: Text('Entry B')),
			),
		Container(
		height: 50,
		color: Colors.amber[100],
		child: const  Center(child: Text('Entry C')),
		),
	],
);
```
- Example of a List View that uses `builder` or `separated` (for divider) with a sample list of variables
```dart
final  List<String> entries = <String>['A', 'B', 'C']; 
final  List<int> colorCodes = <int>[600, 500, 100];

Widget _buildListView(BuildContext context){
	return ListView.builder(
	padding: EdgeInsets.all(8),
	scrollDirection: Axis.vertical,
	itemCount: entries.length, 
	itemBuilder: (context, index) => Container(
		height: 50,
		color: Colors.blue[colorCodes[index]],
		child: Center(child: Text('Entry ${entries[index]}')),
		),
	);
}
```

### GridView
- Same like ListView but children is placed in a row and column.
- Number of columns are defined via `crossAxisCount` param number.
- Example: 
```dart
Widget  sampleGrid = GridView.count(
	primary: false,
	padding: const  EdgeInsets.all(20),
	crossAxisSpacing: 10,
	mainAxisSpacing: 10,
	crossAxisCount: 2, //2 columns
	children: <Widget>[
		Container(
			padding: const  EdgeInsets.all(8),
			color: Colors.teal[100],
			child: const  Text("He'd have you all unravel at the"),
			),
		Container(
			padding: const  EdgeInsets.all(8),
			color: Colors.teal[200],
			child: const  Text('Heed not the rabble'),
			),
		Container(
			padding: const  EdgeInsets.all(8),
			color: Colors.teal[300],
			child: const  Text('Sound of screams but the'),
			),
		Container(
			padding: const  EdgeInsets.all(8),
			color: Colors.teal[400],
			child: const  Text('Who scream'),
			),
		],
	);
```
- Example of using Builder like ListView
```dart
final  List<String> entries = <String>['A', 'B', 'C']; 
final  List<int> colorCodes = <int>[600, 500, 100];
Widget  _buildGridView(BuildContext  context) {
	return  GridView.builder(
		gridDelegate:
			const SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2),
		itemCount: entries.length,
		itemBuilder: (context, index) => Container(
			height: 50,
			color: Colors.green[colorCodes[index]],
			child: Center(
				child: Text('Entry ${entries[index]}'),
				),
			)
		);
	}
```

### Stack
- Similar to FrameLayout in Android. You can stack children on each other but cannot change the position of children relative to their size or Stack's max size.

### Wrap
- Similar to `Row` and `Column` but it will wrap the next children if there isn't enough space.
```dart
Widget  wrapWidget = Wrap(
	direction: Axis.horizontal,
	spacing: 8.0, // gap between adjacent children
	runSpacing: 4.0, // gap between lines
	children: [
		Container(
			padding: const  EdgeInsets.all(8),
			color: Colors.teal[100],
			child: const  Text("He'd have you all unravel at the"),
			),
		Container(
			padding: const  EdgeInsets.all(8),
			color: Colors.teal[200],
			child: const  Text('Heed not the rabble'),
			),
		Container(
			padding: const  EdgeInsets.all(8),
			color: Colors.teal[300],
			child: const  Text('Sound of screams but the'),
			),
		Container(
			padding: const  EdgeInsets.all(8),
			color: Colors.teal[400],
			child: const  Text('Who scream'),
			),
		],
	);
```

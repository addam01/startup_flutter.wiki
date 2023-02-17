**Dev note: This is for if you want to have one child in a parent widget via `child:` param name**
### Align
- A widget that aligns its `child` within itself
- Sample that Align is used to align the logo to top right within it's container
```dart
Widget  alignWidget = Center(
	child: Container(
		height: 120.0,
		width: 120.0,
		color: Colors.blue[50],
		child: const  Align(
			alignment: Alignment.topRight,
			child: FlutterLogo(
			size: 60,
			),
		),
	),
);
```

### AspectRatio
- A widget that attempts to size the child to a specific aspect ratio.
- Example of setting to a 16 : 9 aspect ratio:
```dart
Widget  aspectWidget = Container(
	color: Colors.blue,
	alignment: Alignment.center,
	width: double.infinity,
	height: 100.0,
	child: AspectRatio(
		aspectRatio: 16 / 9,
		child: Container(
		color: Colors.green,
		),
	),
);
```

### ConstraintBox
- A widget that imposes additional constraints on its child.
- Example if you want a child `Card` of minimum height of 50 logical px:
```dart
ConstrainedBox( 
	constraints: const BoxConstraints.expand(), 
	child: const Card(
		child: Text('Hello World!')
		), 
	);
```

### SingleChildScrollView
- A NestedScrollView for a single `child` widget, useful when you have a single box that will normally be entirely visible, for example a clock face in a time picker, but you need to make sure it can be scrolled if the container gets too small in one axis (the scroll direction)
- Example of this widget with a single child `Row`
```dart
Widget  singleChildScroll = SingleChildScrollView(
	child: ConstrainedBox(
		constraints: BoxConstraints(
			minHeight: 50,
			),
		child: Column(children: [
			//Some child widget that will auto scrollable when parent can't fit
			]
		),
	),
);
```

### Flexible and Expandable
- Both must be a `descendant of a Row or Column` parent.
- For `Flexible`gives a child of a [Row](https://api.flutter.dev/flutter/widgets/Row-class.html), [Column](https://api.flutter.dev/flutter/widgets/Column-class.html), or [Flex](https://api.flutter.dev/flutter/widgets/Flex-class.html) the flexibility to expand to fill the available space in the main axis.
- Unlike `Expandable`, Flexible doesn't require it's child to fill entire view.
- Example of Flexible that has multiple child `Containers`
```dart
Widget  flexColumn = Column(
	children: [
		Flexible(
			flex: 3, //Takes weight of 3
			child: Container(
				height: 100,
				color: Colors.cyan,
				),
			),
		Flexible(
			flex: 2, //Takes weight of 2
			child: Container(
			color: Colors.teal,
			)
		)
	], //Flex total 3 + 2 = 5
);
```
-  For `Expandable`widget makes a child of a [Row](https://api.flutter.dev/flutter/widgets/Row-class.html), [Column](https://api.flutter.dev/flutter/widgets/Column-class.html), or [Flex](https://api.flutter.dev/flutter/widgets/Flex-class.html) expand to fill the available space along the main axis (e.g., horizontally for a [Row](https://api.flutter.dev/flutter/widgets/Row-class.html) or vertically for a [Column](https://api.flutter.dev/flutter/widgets/Column-class.html)). If multiple children are expanded, the available space is divided among them according to the [flex](https://api.flutter.dev/flutter/widgets/Flexible/flex.html) factor.
```dart
Widget  expandableRow = Row(
	children: [
		Expanded(
			child: Container(
			color: Colors.amber)
			),
		Expanded(child: Container(color: Colors.black)),
		Expanded(child: Container(color: Colors.red), flex: 2)
		],
	);
```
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
### Basic Constraint rules
**Rule 1**
- The main parent is not constraints are default to `fill_parent` both width and height

**Rule 2**
- Child constraint cannot be more than parent.
- If parent is `100x100`, child cannot be more than that value.

**Rule 3**
- If layout is 3n nested, and the 2n parent hasn't set constraint. The 2n parent size will take the 3n child size considering parent.
- Example:
```dart
Center( //1n Parent no param, default to math_parent
  child: Container( //2n Parent got padding, size will match child but got padding
    padding: const EdgeInsets.all(20.0),
    color: red,
    child: Container(color: green, width: 30, height: 30), //3n child got size defined
  ),
)
```

### ConstrainedBox
- A layout that imposed additional constraints form it's `constraints` param onto its child
- If child param size exceed it'll be overridden by the `constrainedbox`
```dart
Center(
  child: ConstrainedBox(
    constraints: const BoxConstraints(
      minWidth: 70,
      minHeight: 70,
      maxWidth: 150,
      maxHeight: 150,
    ),
    child: Container(color: red, width: 100, height: 100),//child cannot exceed 150
  ),
)
```

### UnconstrainedBox
- Allows the child to be any size it wants, but will produce warning when overflow
```dart
UnconstrainedBox(//matches parent
  child: Container(color: red, width: 4000, height: 50),//overflow
)
```

### OverflowBox
- Allows the child to be any size and will not produce warning when overflow
```dart
OverflowBox(//matches parent
  minWidth: 0.0,
  minHeight: 0.0,
  maxWidth: double.infinity,
  maxHeight: double.infinity,
  child: Container(color: red, width: 4000, height: 50), //overflow
)
```

### FittedBox
- A flexible constraint layout that resizes the child if there are overflow
```dart
Center(//matches parent
  child: FittedBox(//will resize the font of text if there are overflow
    child: Text(
        'This is some very very very large text that is too big to fit a regular screen in a single line.'),
  ),
)
```

### Tight vs Loose constraints
- `Tight` constraints offers a single possibility, an exact size
```dart
BoxConstraints.tight(Size size)
   : minWidth = size.width,
     maxWidth = size.width,
     minHeight = size.height,
     maxHeight = size.height;
```
- `Loose` constraints set the **maximum** width and height, but allow the child to be as small as possible
```dart
BoxConstraints.loose(Size size)
   : minWidth = 0.0,
     maxWidth = size.width,
     minHeight = 0.0,
     maxHeight = size.height;
```
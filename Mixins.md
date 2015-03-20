![Mixins](http://s8.postimg.org/yh6hq2b9x/mixins.png)
> Has some mixins that will help you.

## Usage
```sass
@import "mussarela/mussarela/addons";
```
## Functions

#### Border radius
Provide an easy way to set border radius to some directions.

**Params**
> border-radius($radius);

```sass
.element {
  @include border-top-radius(50px);
  @include border-bottom-radius(50px);
  @include border-left-radius(50px);
  @include border-right-radius(50px);
}
```

#### Clearfix
Include clearfix.

```sass
.element {
  @include clearfix;
}
```

#### Coverer
Force an element to fill the screen or parent element.

```sass
.element {
  @include coverer;
}
```

#### Horizontal center
Center an element horizontaly.

```sass
.element {
  @include h-center;
}
```

#### Media
This mixins is a little bit big, so we've a page for him.

#### Placeholder
Set the color of an element's placeholder text.

```sass
.element {
  @include placeholder {
    // your styles here
  }
}
```
#### Position

**Params**
> position($position, $cordinates);

```sass
.element {
  @include position(absolute, 10px 10px);
}
```

#### Selection

```sass
@include selection {
  // your styles here
}
```
#### Triangle
Provide an easy way to do CSS triangle.

**Params**
> triangle($direction, $color, $size)

```sass
.element {
  @include triangle(top, red, 10px);
}
```

**Params**
> truncate ($width);

#### Truncate
This mixin will truncate text, adding an ellipsis to represent overflow.

```sass
.element {
  @include truncate(200px);
}
```

#### Vertical center
Align an element verticaly

```sass
.element {
  @include v-center;
}
```

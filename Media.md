![Media](http://s8.postimg.org/vkjgps5g5/media.png)
>This mixin allow you to lead with media queries with a simple way!

## Install
```sass
@import "mussarela/mussarela/mixins/media";
```
## Settings
If you look in `mussarela/settings`, you'll find your two files with options:

**Breakpoint**
You can add some options of breakpoint to use with your media mixin.
```sass
$breakpoints: (
  'phone': 320px,
  'tablet': 768px,
  'desktop': 1024px
) !default;
```

**Iterval-units**
Define your units to use with values in your media mixin.
```sass
$unit-intervals: (
  'px': 1,
  'em': 0.01,
  'rem': 0.1
) !default;
```

## Usage
To use you can set your variables from breakpoint or units.
eg:

Using your breakpoint variables.
```sass
.element {
  background-color: #222;
  width: 80%;
  
  @include media('>=phone') {
    width: 100%;
  }
}
```

Using simple units.
```sass
.element {
  background-color: #222;
  width: 80%;
  
  @include media('>200px') {
    width: 100%;
  }
}
```

**Possible operators:**
`>=`
`<=`
`>`
`<`

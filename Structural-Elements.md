Structural elements are used to arrange elements in relation to each other.

### Table

![](http://tappqa.tobit.com/training/st/githubimages/table.png)

The chayns® API provides you with a responsive table system that is easy to use. The sourrounding div element needs the class "table". Rows can be added with the class "table__row" and cells with "table__cell"'.
```HTML
<div class="table">
  <div class="table__row">
    <div class="table__cell">1-1</div>
    <div class="table__cell">1-2</div>
  </div>
  <div class="table__row">
    <div class="table__cell">2-1</div>
    <div class="table__cell">2-2</div>
  </div>
</div>
```

### Equalizer

![](http://tappqa.tobit.com/training/st/githubimages/equalizer.png)

You can create container with equal dimensions by using a few data attributes. Apply the data-equalizer attribute to a parent container. Then apply the "data-equalizer-width", "data-equalizer-height" or "data-equalizer-both" attribute to each element you'd like to have an equal dimension. The dimension will always be equal to that of the biggest element. To nest elements you need to add an id to the attribute of the elements that belong to the same group. To equalize components after the dom is ready invoke "chayns.ui.equlizer.init()".
```HTML
<div data-equalize="buttons">
  <button data-equalize-width="buttons"  class="button">LongButton</button>
  <button data-equalize-width="buttons"  class="button">Short</button>
  <button data-equalize-width="buttons"  class="button">Button</button>
</div>
```

### Basic Grid
The chayns® API provides you with a responsive grid system that is easy to use. The grid design is similar to a table. You can define how many columns should exist per device. The surrounding div element needs the class "grid" and the class "grid__item" should be assigned to the inner-divs.
```HTML
<div class="grid">
  <div class="grid__item">Sample 1</div>
  <div class="grid__item">Sample 2</div>
</div>
```

### Dekstop Grid
The grid system works with proportions. You can assign multiple devices to one item. ".col-1-2-desktop" defines, that - on a desktop - the item should take one half of the column's width.
```HTML
<div class="grid">
  <div class="grid__item col-1-2-desktop">Sample 1</div>
  <div class="grid__item col-1-2-desktop">Sample 2</div>
  <div class="grid__item col-1-2-desktop">Sample 3</div>
  <div class="grid__item col-1-2-desktop">Sample 4</div>
</div>
```

### Mobile Grid
The grid system works with proportions. You can assign multiple devices to one item. The class ".col-1-1-mobile" specifies that the item should occupy the full width on a mobile device.
```HTML
<div class="grid">
  <div class="grid__item col-1-1-mobile">Sample 1</div>
  <div class="grid__item col-1-1-mobile">Sample 2</div>
</div>
```
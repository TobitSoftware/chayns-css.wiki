Accordions are used as fold out tables. You can hide content in them. Accorions that should close each other must be asigned to the same data-group attribute.

Check out this <a target="_blank" href="https://design.chayns.net/Accordions">samples</a>.


### Basic Accordion
The basic accordion just contains text and other content. It is possible to specify an intro text that is seperated from the content in the body.
```HTML
<div class="accordion">
  <div class="accordion__head">Sample</div>
  <div class="accordion__body">
    <div class="accordion__intro">Here is the accordion intro.</div>
    <div class="accordion__content">Here is your sample</div>
  </div>
</div>
```

### Wrapped Accordion
The wrapped accordion is displayed inside another accordion and is used to split content that is part of the accordions topic. Add "accordion--wrapped" to the inner accordions.
```HTML
<div class="accordion">
  <div class="accordion__head">Sample</div>
  <div class="accordion__body">
    <div class="accordion accordion--wrapped">
      <div class="accordion__head">Wrapped Sample 1</div>
      <div class="accordion__body">
        <div class="accordion__content">Here is your Sample</div>
      </div>
    </div>
    <div class="accordion accordion--wrapped">
      <div class="accordion__head">Wrapped Sample 2</div>
      <div class="accordion__body">
        <div class="accordion__content">Here is your Sample</div>
      </div>
    </div>
  </div>
</div>
```

### List Accordion
The class "accordion__item" is used to display a list of items that don't need a body.
```HTML
<div class="accordion">
  <div class="accordion__head">Sample</div>
  <div class="accordion__body">
    <div class="accordion__content">Here is your sample content.</div>
    <div class="accordion__item">Sample Item 1</div>
    <div class="accordion__item">Sample Item 2</div>
    <div class="accordion__item">Sample Item 3</div>
  </div>
</div>
```

### Fixed Accordion
A fixed accordion is used to display content that should always be visible (you can't open/close the accordion). To open the accordion when the page loads add the class "accordion--open" to it. If you want to hide the arrow use "no-arrow" on the accordion head.
```HTML
<div class="accordion accordion--fixed accordion--open">
  <div class="accordion__head no-arrow">Sample</div>
  <div class="accordion__body">
    <div class="accordion__content">Here is your sample content.</div>
  </div>
</div>
```

### Parameter
You can customize the accordions to your liking. There are a lot of parameters that allow you to change every aspect of the accordion
```HTML
/*Basic accordion class*/ 
 .accordion 

 /*Opens accordion on load*/ 
.accordion--open 

 /*Used for accordions that are displayed as inner accordion*/ 
 .accordion--wrapped 

 /*Deactivates the accordion*/ 
 .accordion--disabled 

 /*Fixes the accordion*/ 
 .accordion--fixed 

 /*Head of the accordion*/ 
 .accordion__head 

 /*Removes the arrow from the head*/ 
 .no-arrow 

 /*Allows elements contained in the head to open/close the accordion*/ 
 .accordion--trigger 

 /*Shortens the text in the head*/ 
 .ellipsis 

 /*Body of the accordion can hold other accordions and/or content */ 
 .accordion__body 

 /*accordion content*/ 
 .accordion__content 

 /*accordion item*/ 
 .accordion__item 

 /*badge for accordion head. Insert new  div into accordion head div*/ 
 .badge 

 /*Set content or badge to right*/ 
 .right 

 /*Allows to close other accordions on open a new accordion with the same value for data-group attribute*/ 
 data-group="value" 
```
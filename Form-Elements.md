Forms are used to allow the user different kinds of input possibilities. Chayns provides different kinds of inputs. You can choose between the following types.

### Validation
It is now possible to validate inputs by using the validate attribute with a regular expression. If the entered text isn't valid, the text color turns red, otherwise it turns to the default text color.
```HTML
<input type="text" class="input" placeholder="Only accepts one 'a'" validate="^a$">
```

### Input
The input field is used to get free input from the user (e.g. name). The placeholder should describe the kind of input that is expected.

Check out this <a href="https://design.chayns.net/Textinputs">samples</a>.
```html
<input class="input" type="text" placeholder="sample" required>
```

### Responsive Input
Similar to the usual input. The placeholder is contained in the label element and has a different animation than the normal input.

Check out this <a href="https://design.chayns.net/Textinputs">samples</a>.
```html
<div class="input-group">
  <input class="input" type="text" required>
  <label>sample</label>
</div>
```

### Textarea
The textarea is used if the input field is too small for the expected text (e.g. description texts). The placeholder should describe the kind of input that is expected.

Check out this <a href="https://design.chayns.net/Textinputs">samples</a>.
```html
<textarea class="input"  placeholder="Long Sample"  type="text"></textarea>
```

### Autogrow Textarea
The textarea is used if the input field is too small for the expected text (e.g. description). The autogrow attribute changes the height of the textarea to match the height of it's content. If the item was added after chayns was ready, the function chayns.ui.autogrow.init() has to be executed.

Check out this <a href="https://design.chayns.net/Textinputs">samples</a>.
```html
<textarea class="input" autogrow placeholder="placeholder"></textarea>
```

### Checkbox
The checkbox is used when the user is meant to choose between a set number of options.

Check out this <a href="https://design.chayns.net/Checkboxen">samples</a>.
```html
<input type="checkbox"  class="checkbox"  name="check"  id="check">
<label for="check">Sample</label>
```

### Radio-Button
The radio button is used to allow the user to select between different items. Only one item can be selected at a time.

Check out this <a href="https://design.chayns.net/Checkboxen">samples</a>.
```html
<input name="sampleRadio" type="radio" class="radio" id="radio">
<label for="radio">Sample 1</label>
<input name="sampleRadio" type="radio" class="radio" id="radio2">
<label for="radio2">Sample 2</label>
```

### Button
The basic button is used to execute a specific function. It must be centered below or above the text. To disable the button add the class "button--disabled" to it.

Check out this <a href="https://design.chayns.net/Buttons">samples</a>.
```html
<div style="text-align: center">
  <button class="button">Sample</button>
</div>
```

### Choose-Button
The choosebutton is used to allow the user to select an option. It must be aligned to the right. To disable the button add the class "button--disabled" to it.

Check out this <a href="https://design.chayns.net/Buttons">samples</a>.
```html
<div style="text-align: right">
  <button class="choosebutton">Sample</button>
</div>
```

### Toggle-Button
The toggle button is used to allow the user to change the state of a value. It can be activated or deactivated and is aligned to the right of the text that discribes it's functionallity.

Check out this <a href="https://design.chayns.net/Checkboxen">samples</a>.
```html
<input type="checkbox" class="switch" id="switch">
<label for="switch" data-on="On" data-off="Off"></label>
```

### Person Finder
This element allows you to search for chayns® users by using an input. To search for person, the user must be logged in. The result will be shown, when the result has less than 20 user. The users a sorted based to the connected sites with the user, that search for the users. It is also possible to search by PersonID.
```html
<input id="test" type="text" class="input" finder="person" placeholder="name" style="width: 100%" />
<script>
  var finder = document.querySelector("#test");
  finder.addEventListener("finderChange", function (data) { console.log(data.user); });
</script>
```
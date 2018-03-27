## Chayns environment classes
At the top `<html>` tag, there are a few classes which start with the word `chayns`. They give you information about the 
environment of your chayns® site. You can use them as parent css class to customize your styles depending to the environment.

### Color modes
With help of `chayns-color-mode--X` class, you are able to make your tapp ready for bright and dark mode.

```SCSS
.sampleClass {
  &.chayns__background-color--10 {
    width: 100px;
    height: 100px;
    // Normal mode
    .chayns-color-mode--0 & {
      background-color: white;
      &:before {
        content: "normal mode";
      }
    }
    // Dark mode
    .chayns-color-mode--1 & {
      background-color: black;
      &:before {
        content: "dark mode";
      }
    }
    // Bright mode
    .chayns-color-mode--2 & {
      &:before {
        content: "bright mode";
      }
    }
  }
}
```

### Device settings
With help of the following `chayns--X` classes, you can show different pages to the user depending on his device.

```SCSS
.sampleClass1{
  // Desktop (desktop site)
  .chayns--desktop &{
    &:before {
      content: "desktop";
    }
  }
}
.sampleClass2{
  //Web (desktop & mobile site)
  .chayns--web &{
    &:before {
      content: "web";
    }
  }
}
.sampleClass3{
  //Mobile (mobile site)
  .chayns--mobile &{
    &:before {
      content: "mobile";
    }
  }
}
.sampleClass4{
  //App (app)
  .chayns--app &{
    &:before {
      content: "app";
    }
  }
}
```

With help of `chayns-os--X` and `chayns-browser--X` classes, you can specify the browser and operating system of the device.
Available browsers are Chrome, Firefox, IE, Safari, Opera and Edge, available operating systems are Android, iOs and webshadow (website).
If you need to know that chayns is ready, you can use the class `chayns-ready`.

## Colors
chayns® sites always have a specific site color, which the manager can set for himself. In addition, chayns® reserves 
certain colors, which are used specifically for warnings, specific numbers, etc.

### Site color
To use the site color as text-, background- or border color, you can use this classes:

+ `chayns__color--X`
+ `chayns__background-color--X`
+ `chayns__border-color--X`

You need to replace the X with the intensity of your color in percent. Here's an example:

```HTML
<div class="chayns__color--80">
    Hello World!
</div>
<div class="chayns__background-color--25 chayns__border-color--60">
    Hello World!
</div>
```

The classes are available in 5%-Steps.

### Standard colors
There are a few colors which must be used in the following cases:

+ Text color: `#222222` (gray, 87%)
+ Green colored icons: `#20c65a` (green)
+ Confirmation button: `#4c993d` (green)
+ Negative numbers: `#d43d32` (red)
+ Hint (icon and border color): `#f5a510` (dark yellow)
+ Hint (background color): `#fffecd` (light yellow)

### Additional colors
For charts, the site color is usually not enough. In this case, a selection of other colors must be used.

+ Color 1: `#009688` (blue green)
+ Color 2: `#3bbf4f` (green)
+ Color 3: `#a9d753` (light green)
+ Color 4: `#f1c141` (yellow)
+ Color 5: `#f79c31` (orange)
+ Color 6: `#9a1418` (dark red)
+ Color 7: `#ed3e43` (red)
+ Color 8: `#c14069` (magenta)
+ Color 9: `#c97aa7` (pink)
+ Color 10: `#835294` (violet)

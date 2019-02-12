## Chayns environment classes
At the top `<html>` tag, there are a few classes which start with the word `chayns`. They give you information about the 
environment of your chayns® site. You can use them as parent css class to customize your styles depending to the environment.

### Color modes
With help of `chayns-color-mode--X` class, you are able to make your tapp ready for bright and dark mode.

```SCSS
// Normal mode
.chayns-color-mode--0 & {
  &:before {
    content: "normal mode";
  }
}
// Dark mode
.chayns-color-mode--1 & {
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
```

### Device settings
The following `chayns--X` classes will help you displaying different pages to the user depending on his device.

```SCSS
// Desktop (desktop site)
.chayns--desktop &{
    &:before {
      content: "desktop";
    }
}
//Web (desktop & mobile site)
.chayns--web &{
    &:before {
      content: "web";
    }
}
//Mobile (mobile site)
.chayns--mobile &{
    &:before {
      content: "mobile";
    }
}
//App (app)
.chayns--app &{
    &:before {
      content: "app";
    }
}
```

With the `chayns-os--X` and `chayns-browser--X` classes, you can specify the browser and operating system of the device.
Available browsers are Chrome, Firefox, IE, Safari, Opera and Edge, available operating systems Android, iOs, webshadow (website) and noOS.
If you need to know that chayns is ready, you can use the class `chayns-ready`.

## Colors
chayns sites always have a specific site color, which the manager can set for himself. In addition, chayns reserves 
certain colors, which are used specifically for warnings, specific numbers, etc.

### Site color
To use the site color as text-, background- or border color, you can use this classes:

+ `chayns__color--X-Y`
+ `chayns__background-color--X-Y`
+ `chayns__border-color--X-Y`

You need to replace the X with the color set and the Y with gradation. If you don't set X and Y, you will get the pure site color.
This are the available color sets:

- Mixed site colors
    - white[6]
    - light[4]
    - medium[4]
    - dark[3]
- Static colors
    - shades[8]
    - red[4]
    - yellow[4]
    - green[4]

Here's an example:

```HTML
<div class="chayns__color--white-3">
    Hello World!
</div>
<div class="chayns__background-color--dark-2 chayns__border-color--shades-7">
    Hello World!
</div>
```

Media elements allows you to create an image gallery or to upload images to your tapp.

<a href="http://developers.chayns.net/MediaElements">Here</a> is a showcase to get you a better picture.

### Gallery
This element will display images. You may provide one or more images that will be displayed.
```HTML
<div gallery="identifier">
  <div class="gallery__item"  style="background-image: url()"></div>
</div>
```

### Image Upload
This element adds styles for a proper image upload element. But you still need to provide the functionality.
```HTML
<div class="image-upload">
  <div class="image-upload__image"  style="background-image: url()">
    <div class="image-upload__remove"></div>
  </div>
  <div class="image-upload__upload">
    <div class="image-upload__add">Image</div>
  </div>
</div>
```
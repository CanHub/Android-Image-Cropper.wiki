## uri.getPath() return "content://" and not "file://"
- Being fixed here: https://github.com/CanHub/Android-Image-Cropper/pull/107

With the new Android 11 rollout, the permissions for storage changed ([Read More](https://developer.android.com/about/versions/11/privacy/storage)) because of this the app is enforce to use **scope storage** and not **external storage**.

We understand this cause some issues with how the library was used before, but was an Android OS update that we need adapt. If you know another possible solution that won't break any OS please open on PR for it! Thanks

- You can see this case when using the [taken photos guide](https://developer.android.com/training/camera/photobasics)
> Note: We are using getUriForFile(Context, String, File) which returns a content:// URI. For more recent apps targeting Android 7.0 (API level 24) and higher, passing a file:// URI across a package boundary causes a FileUriExposedException. Therefore, we now present a more generic way of storing images using a FileProvider.

- [Deprecate WRITE_EXTERNAL_STORAGE permission](https://developer.android.com/training/data-storage/shared/media#scoped_storage_enabled)
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
                 android:maxSdkVersion="28" />
```

- [Android 11 Storage FAQ](https://medium.com/androiddevelopers/android-11-storage-faq-78cefea52b7c)

## How to start the crop rectangle to completely fit the image?
Use `cropInitialCropWindowPaddingRatio` attribute and set it to 0.

## How can I set crop shape to square/circle?
Set `cropFixAspectRatio` attribute to `true` and `cropAspectRatioX`, `cropAspectRatioY` to `1`.

## Why is the cropped image rectangular when I used oval crop shape?
The resulting cropped image is always rectangular simply because bitmaps are.  
Usually, the oval shape is created during rendering of the image, there are many [solutions](https://github.com/hdodenhof/CircleImageView) for it.  
But if you do want the resulting image pixels to reflect the oval shape you can use `CropImage.toOvalBitmap(Bitmap)` helper method that does exactly that.

## There are no buttons on `CropImageActivity`
If your main theme has `NoActionBar` then you need to specify on the activity to use theme with action bar
```xml
<activity android:name="com.theartofdev.edmodo.cropper.CropImageActivity"
    android:theme="@style/Base.Theme.AppCompat" />
```

## Fragment `onActivityResult` doesn't work
Make sure you call `start(Context, Fragment)` overload.  
Make sure you call `super` if you override the `onActivityResult` in the activity.  
See [["Using built-in Crop Image Activity"|Using built-in CropImageActivity]].

##  How to change pick image chooser title?
Use `pick_image_intent_chooser_title` string resource or `CropImage.getPickImageChooserIntent(context, title, includeDocuments)` intent creation method.

## Selecting camera from pick image chooser doesn't work on Android Marshmallow
If you request `<uses-permission android:name="android.permission.CAMERA"/>` permission in the manifest then you must explicitly request `Manifest.permission.CAMERA` permissions at runtime.  
See [["Pick image for cropping from Camera or Gallery"|Pick image for cropping from Camera or Gallery]] for sample code and [this issue](https://github.com/ArthurHub/Android-Image-Cropper/issues/71) for more details.

## Why image captured from Camera is blurred or low quality?
You are probably using the thumbnail image.  
You need to set the EXTRA_OUTPUT to a path and camera will save the full image to this path.  
```java
Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
Uri outputFileUri = Uri.fromFile(new File(context.getExternalCacheDir().getPath(), "pickImageResult.jpeg"));
intent.putExtra(MediaStore.EXTRA_OUTPUT, outputFileUri);
```

## How can I limit the size of the cropped image?
Use requested size parameters to resize the cropped image to the requested size.
```java
CropImage.activity(imageUri)
  .setRequestedSize(500, 500, CropImageView.RequestSizeOptions.RESIZE_INSIDE)
  .start(this);
```

## How do I use custom request code for Crop Activity?
Get the intent and start it manually:
```java
Intent intent = CropImage.activity(imageUri)
  .getIntent(getContext());
startActivityForResult(intent, myCode);
```

## Changing `crop_image_menu_rotate_left` doesn't work
Make sure you replaced all 4 dpi variations resources (hdpi, xhdpi, xxhdpi, xxhdpi) and rebuild the project.

## When I get cropped image it all shown black
Your image may be too large and you are hitting max allowed texture size limitation ([example question](https://stackoverflow.com/questions/15313807/android-maximum-allowed-width-height-of-bitmap)).
You can limit the size of the resulting cropped image, see [how-can-i-limit-the-size-of-the-cropped-image](https://github.com/CanHub/Android-Image-Cropper/wiki/FAQ#how-can-i-limit-the-size-of-the-cropped-image).



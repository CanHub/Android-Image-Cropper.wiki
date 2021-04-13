1. Include the library
- Add the JitPack repository to your build file. Add it in your root build.gradle at the end of repositories:
```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
````
- Add the dependency
```
dependencies {
    implementation 'com.github.CanHub:Android-Image-Cropper:x.x.x'
}
```

2. Add `CropImageActivity` into your AndroidManifest.xml
 ```xml
<activity android:name="com.canhub.cropper.CropImageActivity"
  android:theme="@style/Base.Theme.AppCompat"/> <!-- optional (needed if default theme has no action bar) -->
 ```

3. Start `CropImageActivity` using builder pattern from your activity
 ```kotlin
class MainActivity {
    private fun startCrop() {
        // start picker to get image for cropping and then use the image in cropping activity
        CropImage
            .activity()
            .setGuidelines(CropImageView.Guidelines.ON)
            .start(this)

        // start cropping activity for pre-acquired image saved on the device
        CropImage
            .activity(imageUri)
            .start(this)

        // for fragment (DO NOT use `getActivity()`)
        CropImage
            .activity()
            .start(requireContext(), this)
    }
}
 ```

4. Override `onActivityResult` method in your activity to get crop result
 ```kotlin
class MainActivity {
    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
         if (requestCode == CropImage.CROP_IMAGE_ACTIVITY_REQUEST_CODE) {
             val result = CropImage.getActivityResult(data)
             if (resultCode == Activity.RESULT_OK) {
                 val resultUri: Uri? = result?.uriContent
                 val resultFilePath: String? = result?.getFilePath(requireContext())
             } else if (resultCode == CropImage.CROP_IMAGE_ACTIVITY_RESULT_ERROR_CODE) {
                 val error = result!!.error
             }
         }
     }
}
 ```

#### Custom request code
If you need to customize request code for the activity you can get the intent from the builder and start the activity manually.
```kotlin
val intent = CropImage.activity(imageUri).getIntent(getContext())

startActivityForResult(intent, myRequestCode)
```

#### Fragment
You can start the `CropImageActivity` from the fragment and receive the result in the fragment `onActivityResult` method.  
Using AppCompat fragment is the best option that allows you to use direct start method:
```kotlin
CropImage.activity(imageUri).start(getContext(), this) // (DO NOT use `getActivity()`)
```
otherwise you can get the intent and start the activity manually:
```kotlin
val intent = CropImage.activity(imageUri).getIntent(getContext())
startActivityForResult(intent, CropImage.CROP_IMAGE_ACTIVITY_REQUEST_CODE)
```
Note: If you override the `onActivityResult` of the activity then you must call `super.onActivityResult(requestCode, resultCode, data);` as the first line, otherwise the fragment will not receive the result.

#### Theme
The activity class is derived from `AppCompatActivity` so the theme used by it must derive from `AppCompat` theme.  
If your main theme has `NoActionBar` then you need to specify on the activity to use theme with action bar.  
```xml
<activity android:name="com.canhub.cropper.CropImageActivity"
    android:theme="@style/Base.Theme.AppCompat" />
```
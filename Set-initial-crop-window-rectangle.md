By default the initial crop window is set to cover 80% of the cropping image, having 10% padding from the image borders.  
If fixed aspect ratio is set then the larger dimension will fit within padding and the smaller dimension will adjust by aspect ratio restriction.

## Set initial crop window to cover 100% of the cropping image
You can change the initial crop window padding ratio and set it to 0.  

using `CropImage`
```kotlin
cropImage.launch(
    options {
        setInitialCropWindowPaddingRatio(0f)
    }
)
```

or on `CropImageView`:
```xml
<com.canhub.cropper.CropImageView
  xmlns:custom="http://schemas.android.com/apk/res-auto"
  android:id="@+id/cropImageView"
  android:layout_width="match_parent"
  android:layout_height="0dp"
  android:layout_weight="1"
  custom:cropInitialCropWindowPaddingRatio="0"/>
```

### Set initial crop window to specific rectangle
If you know the best initial cropping window rectangle, using face detection for example, you can set it.  
On `CropImage`:
```kotlin
val myRect = Rect(4, 5, 6, 7)
cropImage.launch(
    options {
        setInitialCropWindowRectangle(myRect)
    }
)
```

or on `CropImageView`:
```kotlin
binding.cropImageView.setCropRect(myRect)
```
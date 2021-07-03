![pick image](https://raw.githubusercontent.com/CanHub/Android-Image-Cropper/main/art/pick%20image.gif)

1. **Add permissions to manifest** 
 ```xml
 <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
 <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
 ```

## Use PickImageContract for uri content

```kotlin
private val pickImage = registerForActivityResult(PickImageContract()) { 
    if(it != null) handleUri(it) else showError()
}

// starting to pick the image
private fun startPickImage() {
    pickImage.launch(false)
}
```

## Use PickImageContract for uri path file

We give the option to override the parse method, this should be the most common usage

```kotlin
private val pickImageCustom =
        registerForActivityResult(
            object : PickImageContract() {
                override fun parseResult(resultCode: Int, intent: Intent?): Uri? {
                    if (intent != null) {
                        context?.let {
                            context = null
                            return CropImage.getPickImageResultUriFilePath(it, intent).toUri()
                        }
                    }
                    context = null
                    return null
                }
            }
        ) { if(it != null) handleUri(it) else showError() }

// starting to pick the image
private fun startPickImageCustom() {
    pickImageCustom.launch(false)
}
```

For more details please check the sample in the code. `sample/crop_image/` or `sample/crop_image_java/`
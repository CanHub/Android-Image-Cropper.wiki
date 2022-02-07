> Is really easy to version [3.3.6](https://github.com/CanHub/Android-Image-Cropper/releases/tag/3.3.6)
> For the version 4+ you need to use Activity Contracts, [why we did this](https://github.com/CanHub/Android-Image-Cropper/issues/26)

# Add the new library into build gradle

### Update gradles and implement it
- On project root `build.gradle`

```groovy
  allprojects {
     repositories {
       ....
       maven { url 'https://jitpack.io' }
     }
  }
```

# Update Dependencies
from 
```groovy
implementation 'com.theartofdev.edmodo:android-image-cropper:2.8.0'
``` 
to 
```groovy
implementation 'com.github.CanHub:Android-Image-Cropper:${version}'
```

# Update imports
from 
```groovy
import com.theartofdev.edmodo.cropper.CropImage
import com.theartofdev.edmodo.cropper.CropImageActivity
``` 
to 
```groovy
import com.canhub.cropper.CropImage
import com.canhub.cropper.CropImageActivity
```

# Update xmls
from 
```groovy
<com.theartofdev.edmodo.cropper.CropImageView
``` 
to 
```groovy
<com.canhub.cropper.CropImageView
```

# Android contracts

With one of the latest release we change how we return values from the library call. 

Please check our samples folder (we have one in Java that the community built) so you can use the Activity Contracts. 
If you don't wanna do this now, you can use the latest version with the deprecated methods https://github.com/CanHub/Android-Image-Cropper/releases/tag/3.3.6
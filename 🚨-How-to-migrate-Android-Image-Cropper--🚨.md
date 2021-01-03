> Is really easy

# Add the new library into build gradle

### 1. Update gradles and implement it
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
```
implementation 'com.theartofdev.edmodo:android-image-cropper:2.8.0'
``` 
to 
```
implementation 'com.canhub.cropper:android-image-cropper:${version}'
```

# Update imports
from 
```
import com.theartofdev.edmodo.cropper.CropImage
import com.theartofdev.edmodo.cropper.CropImageActivity
``` 
to 
```
import com.canhub.cropper.CropImage
import com.canhub.cropper.CropImageActivity
```

# Update xmls
from 
```
<com.theartofdev.edmodo.cropper.CropImageView
``` 
to 
```
<com.canhub.cropper.CropImageView
```
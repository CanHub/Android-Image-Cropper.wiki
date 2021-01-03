> Is really easy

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
implementation 'com.canhub.cropper:android-image-cropper:${version}'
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
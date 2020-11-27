> Is really easy

# Add the new library into build gradle

**The library is release with github Packages, if you already have github packages libraris can jump to second step**
### 1. Generate a Personal Access Token for GitHub
Reference: [Github Personal Access Token](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/creating-a-personal-access-token)

- Inside you GitHub account
- Settings -> Developer Settings -> Personal Access Tokens -> Generate new token
- Make sure you select the following scopes (“read:packages”) and Generate a token
![read_package](https://github.com/CanHub/Android-Image-Cropper/blob/main/art/read_package.png?raw=true)
- After Generating make sure to copy your new personal access token. You cannot see it again! The only option is to regenerate a key or create a new key.

There are a few ways to set credentials as Gradle properties or system environment variables.
For example, you can simply set GITHUB_USER & GITHUB_PERSONAL_ACCESS_TOKEN in gradle properties under your **home directory**: ~/.gradle/gradle.properties
**NOT** in the project gradle.properties
This values should not be public or commited to your repository, your CI can use secrets for it

### 2. Update gradles and implement it
- On project root `build.gradle`

```
allprojects {
    repositories {
        // google(), jcenter(), etc...
        mavenCentral()
        maven {
            name = "Android-Image-Cropper"
            url = uri("https://maven.pkg.github.com/CanHub/Android-Image-Cropper")
            credentials {
                username = System.getenv('GITHUB_USER')
                password = System.getenv('GITHUB_PERSONAL_ACCESS_TOKEN')
            }
        }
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
implementation 'com.canhub.cropper:android-image-cropper:1.0.0'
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
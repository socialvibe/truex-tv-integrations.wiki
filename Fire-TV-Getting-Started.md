## Fire TV & Android TV Renderer - Getting Started

The first step is to fetch the latest version of the TruexAdRenderer. The easiest way to add the TruexAdRenderer is via Maven. The renderer will be maintained and distributed on Github.


### Adding the Renderer

In your app's `build.gradle`:

1. Under `repositories`, add a new maven entry with the url: <https://raw.github.com/socialvibe/truex-tv-integrations/android>
2. Under `dependencies`, add `compile 'com.truex:TruexAdRenderer-tv:2.0.0'`


#### Example app's build.gradle

```
apply plugin: 'com.android.application'

android {
    compileSdkVersion 26
    defaultConfig {
        applicationId "com.example.demoapp"
        minSdkVersion 17
        targetSdkVersion 26
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

repositories {
    maven {
        url "https://raw.github.com/socialvibe/truex-tv-integrations/android"
    }
}

dependencies {
    implementation fileTree(include: ['*.jar'], dir: 'libs')
    implementation 'com.android.support:appcompat-v7:26.1.0'
    implementation 'com.truex:TruexAdRenderer-tv:2.0.0'
}
```

* * *

## Next Steps


### Integration Example

Here is [an example][sheppard] of a minimal android application that uses the TruexAdRenderer.

### Google Ad Manager (GAM) DAI SDK Integration Example

Here is a [reference application][gam] that outlines how to use the Google Ad Manager (GAM) DAI SDK with the TruexAdRenderer.

### Integration Documentation

The [TruexAdRenderer documentation][docs] outlines how to use the TruexAdRenderer. Included within the documentation is a description of the public API for the TruexAdRenderer as well as a description of the event flow.

[sheppard]: https://github.com/socialvibe/sheppard
[gam]: https://github.com/socialvibe/truex-tvos-google-ad-manager-reference-app
[docs]: https://github.com/socialvibe/truex-androidtv-integrations/blob/develop/DOCS.md





# Flutter Music App

An open-source Flutter-based music player inspired by Dribbble designs.  

<img src="screenshots/icon-1024.png" height="150em"/>

---

## Features (Android & iOS)

- [x] Search online songs (requires network permission)  
- [x] Beautiful UI with multiple themes (light & dark)  
- [x] Multi-language support (Chinese & English)  
- [x] Background playback  
- [x] Smooth animations  
- [x] Full-fledged example implementation  
- [x] Play / Pause / Stop  
- [x] Previous / Next track  
- [x] Seek functionality  
- [x] Shuffle mode  
- [x] Album art support  
- [x] Playback completion handling  
- [x] Track duration & position updates  
- [x] Favorites  
- [x] Download songs  

---

## Screenshots

### iOS  

#### Light Theme  
| ![](screenshots/image-20200301200224147.png) | ![](screenshots/Screenshot_12.png) | ![](screenshots/Screenshot_13.png) |
| -------------------------------------------- | ---------------------------------- | ---------------------------------- |
| ![](screenshots/Screenshot_15.png)           | ![](screenshots/Screenshot_14.png) | ![](screenshots/Screenshot_16.png) |

#### Dark Theme  
| ![](screenshots/Screenshot_23.png) | ![](screenshots/Screenshot_24.png) | ![](screenshots/Screenshot_25.png) |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| ![](screenshots/Screenshot_27.png) | ![](screenshots/Screenshot_26.png) | ![](screenshots/Screenshot_28.png) |

---

### Android  

<img src="screenshots/image-20200301225614146.png" height="300em" /> 
<img src="screenshots/image-20200301225706637.png" height="300em" /> 
<img src="screenshots/image-20200301225726100.png" height="300em" /> 
<img src="screenshots/image-20200301225840952.png" height="300em" /> 

---

## iOS Setup

Add the following permissions in your `Info.plist` to allow background audio and network access:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
</array>
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>

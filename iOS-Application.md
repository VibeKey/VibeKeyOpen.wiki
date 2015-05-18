# iOS App Reference
The iOS application was created to stream Icecast onto a mobile device. The WMHD Radio Application provides an example of a working iOS app with streaming technology.

## Table of Contents

### [About](https://github.com/VibeKey/VibeKeyOpen/wiki/iOS-Application#about-1)
### [Screenshot](https://github.com/VibeKey/VibeKeyOpen/wiki/iOS-Application#screenshot-1)

## About
### Language Choice
The initial decision was to design the application entirely in the new language Swift. With the many changes in the Swift language (specifically the recent implementation changes in Swift 1.2, we determined that Icecast was more stable and supported by documentation in Objective-C. With the use of **bridging headers**, we were able to use **both Objective-C and Swift together.**

### Moving Forward - Programming Language
The iOS application uses a project library called [FreeStreamer](https://github.com/muhku/FreeStreamer), an open source streamer that uses ShoutCast (or IceCast, in our case) and it's metadata and streams it to the iOS device. Their application was designed entirely in **Objective-C**, so it may be a design choice to migrate the iOS app entirely to Objective-C. Swift is constantly changing and may not always integrate so well with Objective-C.

### How to Use FreeStreamer
FreeStreamer provides excellent documentation on starting a stream in your own project. Follow the guidelines [here](https://github.com/muhku/FreeStreamer/wiki/Using-the-player-in-your-own-project).

## Screenshot
![](https://github.com/VibeKey/VibeKeyOpen/blob/master/Documentation/Pictures/iOS_App.jpg|Width=50px)
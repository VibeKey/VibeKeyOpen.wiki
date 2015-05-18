# iOS App Reference
The iOS application was created to stream Icecast onto a mobile device. The WMHD Radio Application provides an example of a working iOS app with streaming technology.

## Table of Contents

### 1. [About](https://github.com/VibeKey/VibeKeyOpen/wiki/iOS-Application#about)
### 2. [Design Choices](https://github.com/VibeKey/VibeKeyOpen/wiki/iOS-Application#design-choices)
### 3. [Design Requirements](https://github.com/VibeKey/VibeKeyOpen/wiki/iOS-Application#design-requirements)
### 4. [Screenshot](https://github.com/VibeKey/VibeKeyOpen/wiki/iOS-Application#screenshot)

##
## About
### About the iOS Application
The initial iOS application was developed as a demo to determine the possibilities in functionality with an IceCast stream. While the original intent was to highly develop the application by the end of the design period with the initial team, our work was called elsewhere and the front-end and database became the primary concern. Much of the application was not developed by the end of the design period, but the initial framework and plan has been set up.

##
## Design Choices
### Language Choice
The initial decision was to design the application entirely in the new language Swift. With the many changes in the Swift language (specifically the recent implementation changes in Swift 1.2, we determined that Icecast was more stable and supported by documentation in Objective-C. With the use of **bridging headers**, we were able to use **both Objective-C and Swift together.**

### Moving Forward - Programming Language
The iOS application uses a project library called [FreeStreamer](https://github.com/muhku/FreeStreamer), an open source streamer that uses ShoutCast (or IceCast, in our case) and it's metadata and streams it to the iOS device. Their application was designed entirely in **Objective-C**, so it may be a design choice to migrate the iOS app entirely to Objective-C. Swift is constantly changing and may not always integrate so well with Objective-C.

### How to Use FreeStreamer
FreeStreamer provides excellent documentation on starting a stream in your own project. Follow the guidelines [here](https://github.com/muhku/FreeStreamer/wiki/Using-the-player-in-your-own-project).

### Application Layout
The application was set up with a TabBarController connected to several views - including a Stations View, Calendar View, Now Playing View, Search View, Account View, and Settings View. The built in functionality of iOS TabBarControllers allowing the editing and rearranging of the 5 at the bottom of the screen provides additional customization for the user.

The Now Playing View is the most developed, containing upvote and downvote toggle functionality, as well as a play button hooked up to an mp3 file. All icons, images, and art in the app our owned by the Radio Project or are open source and free for use, edited by us. 

The volume bar is functioning, though as iOS does not give us access to the actual system volume, the volume inside the app was purely conceptual and is the internal application volume, which is not controlled by the system's volume buttons but by tap and drag. The system volume and the app volume must be turned up for sound to play. This feature will most likely be deprecated.

### Stations View
The stations view is currently targeted to be designed exactly like the iOS default Music app's radio station page. If you go to the Radio tab, you see multiple stations and can search for and add favorite stations.

## Design Requirements
### IceCast Streaming
The application should be capable of streaming using the FreeStreamer or some similar library of IceCast/ShoutCast streaming. It should store a small buffer (the app size should not increase as it streams) and should remain memory-efficient. Storing metadata from the stream (song title, artist, station name) are also important.

### Core Data/Account Management
The application should store persistent data, including account login information (securely) as well as preferred stations.

### iOS Interface Guidelines
All applications developed for iOS should meet the [iOS Human Interface Guidelines](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/index.html). These are important for any app that plans to be submitted to the Apple App Store.

### Testing with Apple TestFlight
The application should be tested using [Apple TestFlight](https://developer.apple.com/testflight/). The application should pass Beta App Review and be approved for external beta testing. For more information on this, contact Jonathan Jungck at jungckjp@rose-hulman.edu.

## Screenshot
![](https://github.com/VibeKey/VibeKeyOpen/blob/master/Documentation/Pictures/iOS_AppLarge.jpg)
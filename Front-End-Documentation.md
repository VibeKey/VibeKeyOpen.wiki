# About
## Purpose
This page contains most of the front-end application usage for easily finding parts that need to be changed.

## FAQ
### Where are the animations?
Most animations are done using CSS. However, each item is assigned these animations through its corresponding javascript page. 

# Plugins
## Sidr
### Usage
We use sidr to create and maintain the sidebars which pull in and out.

### Known Issues
This can cause problems as the inside of the sidr seems to exist outside the body, such as you would expect with an iFrame. Be aware of this. 

# CSS Code
## Style.cc
This contains all the code needed for the body. However, it also largely pertains to the playlist and all nested objects excluding song items and the sortable list. 

## Animation.css
This contains all CSS for animations. 

## NewsStyle.css
This contains all the styling information for the news.html page/iFrame.

## SongStyle.css
This contains all the styling for every song object. 

## TabStyle.css
This contains all the styling for the tabs area. It also contains the styling for the sortable and sortableli. 

## /sidr/stylesheets/jQuery.sidr.style.css
This contains all the styling for the side menus.

# Javascript
## Hover.js
This page contains a myriad of things. Mainly it pertains to rendering and creating the physical tabs. Tabs can be added, moved, or removed from this script by simply editing the array. It also creates the hover functionality for tabs which causes them to pull out when hovered over.
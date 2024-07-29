This wiki page has the goal to give an overview of the Firefox for iOS features we have in the application, from a user and UI perspective. This overview will not go into each feature in depth, but the goal is that after reading this page, you’ll know the most important ones we’re currently working on, and can hopefully know what we’re discussing during meetings and planning.

## Firefox Homepage
The Firefox Homepage is central in the application. You can reach this page by clicking the home button, by clicking on the URL bar when you want to start a new search, or when you open the application (with the start at home feature). What you see on the Homepage is all customizable. You can remove sections that you don’t want to see.

![Screenshot 2023-10-18 at 1 14 30 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/badab3ad-ba8e-440d-bb7e-f52c2b1d37e6)

### Sections on the Homepage
Sections currently appears in this order:
1. Firefox logo
1. Top sites 
    - Contains sites based on your frequently visited sites. You can pin some sites in there as well. This section also contains a special Google tile by default (due to partnership), and we recently added sponsored tiles in there too (users can turn them off).
1. Recently saved
    - Contains sites you recently bookmarked or saved in your reading list
1. Jump back in
    - Shows up to bring you to your recent tabs, so you can jump back into them and continue what you were doing
1. Recently visited
    - Also called history highlights. As it says, it highlights items from your history according to their weight (based on how often you went, time spent, etc).
1. Thought-provoking stories
    - Contains pocket suggested stories
1. Customize homepage button
    - Brings you to the settings page

### Tips and tricks
- Long pressing on some tiles brings a contextual menu (ex: long press on a top sites tiles or pocket tile)
- Some sections have different layouts if you’re on iPhone, iPad, landscape or portrait mode.
- The Firefox home page in private mode has some sections hidden (ex: jump back in and history highlight).

## Tabs tray
The tabs tray contains different types of tabs like normal tabs, private tabs and tabs synced from other devices (with a Firefox Sync account). It can be opened by clicking on the square with a number icon in the toolbar bar.

### Tips and tricks
- You can delete all tabs with the garbage icon or by clicking on the tab X icon, or create a new tab with the + icon. 
- Tabs in the tabs tray can be long pressed to reorder them. 
- In private mode you can have 0 tabs, but in normal tabs you’ll always have a minimum of 1 tab (if you delete all tabs, a homepage will be created).
- You can long press the tab tray icon in the toolbar to switch mode between private and normal. You can also open a new tab from this menu.

![Screenshot 2023-10-18 at 1 19 46 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/8939a9c9-e062-4363-8cd8-8e6da62266c2)

## Panels
This covers the history, bookmarks, download and reading list panels. This page can be mostly opened from the hamburger menu (there’s actually an extra option to open the bookmarks panel on iPad).

Note that it's possible in the history panel to search for history items.

![Screenshot 2023-10-18 at 1 25 34 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/41391668-bace-4a8f-bc18-ee26f4232b89)

## Long press actions
We have a lot of hidden actions when you long press some icons.

### Back forward list
Can be accessed by long pressing the back or forward arrow when you have navigation history within a tab.

![Screenshot 2023-10-18 at 1 26 41 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/34bcbdf1-3758-45e1-944b-3031fd015b8f)

### Open a new tab popover
Menu to change from private to normal mode, or vice versa. Also, can open or close tabs from there. This can be accessed by long pressing the tab tray icon.

![Screenshot 2023-10-18 at 1 27 12 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/2f366433-7728-42f5-973b-d6561be91ba3)

### Long press on the URL bar
You get those different actions

![Screenshot 2023-10-18 at 1 27 30 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/f4489b6f-27ad-449b-b709-cfce513a5c83)

## Search view controller
When you start typing, you get to see suggestions. Suggestions gets filled in and adjusted when you type. You can see different type of suggestions (apart from the normal search suggestions): 
- From your bookmarks
- From your recent history
- From your opened tabs
- From your remote tabs
At the bottom of the search view controller, you can see the search engine list. It enables user to make a search with a different search engine directly after typing what they want to search.

![Screenshot 2023-10-18 at 1 28 11 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/b7dd7503-8380-4dc3-ac8c-958f9a917d48)

## QR Code
You can scan a QR code with Firefox iOS, either from the URL bar or from quick actions.

![Screenshot 2023-10-18 at 1 28 59 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/b7a81e0a-d929-4aad-a6d0-11f16afa30f5)

![Screenshot 2023-10-18 at 1 29 08 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/9823582f-e295-4309-8b35-e474b725b521)

## Widgets & quick actions
We also have widgets and quick actions to trigger different actions into the app.

![Screenshot 2023-10-18 at 1 29 55 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/89334551-9f57-4cfc-b0b8-10ab4b9d4ddf)

![Screenshot 2023-10-18 at 1 30 05 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/b5459085-d179-48f5-9896-4d09e4c2041b)

## Some web related features

### Night mode
Force a website to be dark. It’s currently done by inverting the colors on the page. It’s not perfect since a website that is already dark will be inverted to white, and some images can get inverted too. Can be turned on from the hamburger menu.

![Screenshot 2023-10-18 at 1 31 04 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/1308945a-07f9-4b89-be28-26de6a738f37)

### Find in page
Find in page enables the user to search in a web page for some words.

![Screenshot 2023-10-18 at 1 31 24 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/36b91733-dbfc-407a-92c9-42ae1ec97a59)

![Screenshot 2023-10-18 at 1 31 36 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/d25ddf49-adaa-4ea1-a9b2-544174276e3f)

### Reader mode
Reader mode is a distraction-free web reader. Text font, size and color can be adjusted. Reader mode pages can be saved in the reader mode panel to be read later on. 

![Screenshot 2023-10-18 at 1 32 12 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/8049c5cb-e5e2-4390-a64b-b90027019a8a)

### Tracking protection
Can be accessed by clicking on the lock icon in the URL bar, or from the settings.

![Screenshot 2023-10-18 at 1 35 07 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/fd918934-7c3a-44aa-81b3-b03b328db5c3)

### Firefox Sync
In code you might see this as FxA which means Firefox Accounts. With an account you can sync tabs, passwords and send links to your other devices and whatnot. You can sign in from the settings and tabs tray synced tabs page.

![Screenshot 2023-10-18 at 1 35 47 PM](https://github.com/mozilla-mobile/firefox-ios/assets/11338480/40ae522d-952b-4dbc-9561-1da77bd63f2a)

### Microsurvey
Can be accessed via the debug menu under Feature Flags in the secret menu (not in production). See more details about the feature [here](https://github.com/mozilla-mobile/firefox-ios/wiki/Microsurvey-Overview).

| Debug Setting | Microsurvey |
| --- | --- |
|![simulator_screenshot_0B813803-D6D8-4F26-AECE-824C4F5CC974](https://github.com/user-attachments/assets/5a3d2a9f-12cb-4361-b7c0-1aca33ed5591) | ![simulator_screenshot_40A03955-FD50-4DBD-B3AC-0CEEC0E2582B](https://github.com/user-attachments/assets/ee6ad903-bd65-4196-9a93-d6372a598ac1) |
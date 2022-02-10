# Overview

The wallpaper feature allows users to set a FireFox provided wallpaper as their background on the FireFox Homepage of the application. Once selected, the wallpaper will remain as the background even if that particular wallpaper was part of a limited time collection and is no longer available.

At the time of this writing, the user cannot upload their own wallpapers.

On `AppDidBecomeActiveNotification`, BVC calls `verifyResources` with checks the integrity of resources for downloadable wallpapers, downloads missing resources, and deletes expired wallpaper resources.

## Features of the wallpaper... feature

* `shipDate` - Wallpapers can be part of the application, but can have a ship date. In other words, they will not show up to users until that date
* `expiryDate` - Wallpapers that are shown to users can have a date that they expire on, and will no longer be available to users afterwards.
* `locales` - Wallpapers can be limited to certain locales. If no locale is specified, it's shown for all locales.

If any of these feature are not specified on a collection, then it's assumed that the respective check for that feature will return `true`. For example, if there is no ship date and no expiry date, the system will assume that it should show the wallpaper for any locales that are specified.


## Main Interface

Most of the work that's required in code is handled through the `WallpaperManager`'s public interfaces. These are:

* `numberOfWallpapers` - the count of the currently available wallpapers
* `currentWallpaperImage` - the image for the currently user selected wallpaper (these are saved separately to account for the fact that, some limited time wallpapers may not be available after the user selects them)
* `currentWallpaper` - the wallpaper object that the user has currently selected
* `currentlySelectedWallpaperIndex` - calculates the index of the currently selected wallpapers for wallpaper settings purposes
* `switchWallpaperFromLogoEnabled` - gets & sets whether or not the user can toggle wallpapers from the homepage button
* `updateSelectedWallpaperIndex` - updates the currently selected wallpaper to one the user has chosen
* `cycleWallpaper` - cycles through the wallpapers, respecting order. If there are 3 wallpapers, and the current one is 1, the cycle is 2 - 0 - 1 repeating
* `getImageAt` - retrieves an image for a specific index. This is not the user's selected wallpaper, but the image for the index requested.
* `getAccessibilityHintForWallpaper` - retrieves the accessibility label for the particular wallpaper
* `runResourceVerification` - verifies the resource integrity of `.downloaded` type wallpapers

## Adding new wallpapers

There are two types of wallpapers, as outlined in the `WallpaperResourceType` enum: `bundled` and `downloaded` and they are, respectively, bundled with the application or downloaded. By default, all FireFox wallpapers will be shipped with the application, and all other wallpapers types will be part of special collections that may either be bundled or downloaded.

### Collections

Wallpapers belong to collections, whether they are default firefox wallpapers or a special collection. To create a new collection, it must be defined in the appropriate place in the `WallpaperDataManager`. If adding a default firefox wallpaper, this can be added in the `firefoxDefaultCollection()`; if adding a special collection, this should be added in the `allSpecialCollections()` function.
 
Here is what the code looks like for adding an example special limited time (available from Jan 1, 2022 until April 30, 2022) & locale (only available in the US) collection in the `allSpecialCollections()` function of the `WallpaperDataManager`:

``` swift
let exampleShipDate = Calendar.current.date(from: DateComponents(year: 2022, month: 1, day:1))
let exampleExpiryDate = Calendar.current.date(from: DateComponents(year: 2022, month: 5, day:1))
let exampleLocales = ["en_US"]
let exampleCollection = WallpaperCollection(wallpaperFileNames: ["exampleWallpaperName",
                                                                 "secondExampleWallpaperName"],
                                            ofType: .themed(type: .exampleProjectType),
                                            shippingOn: exampleShipDate,
                                            expiringOn: exampleHouseDate,
                                            limitedToLocales: exampleLocales)
        
specialCollections.append(projectHouse)
```

### Bundled Resources

All bundled wallpapers must include, as part of the image asset, four files with the following naming schema and characteristics:

1. `example` - the portrait iPhone wallpaper (no suffix)
2. `example_ls` - the landscape iPhone wallpaper (`_ls` suffix)
3. `example_pad` - the portrait iPad wallpaper (`_pad` suffix)
4. `example_pad_ls` - the landscape iPad wallpaper (`_pad_ls` suffix)

# Components of Wallpaper Feature

- `Wallpaper`
    - Base wallpaper class that has information such as wallpaper name, type, locale availability, and ship/expiration dates
    - Does not include images as the requirement for the feature was to be able to store images separately
- `WallpaperCollections`
    - A collection of wallpapers defining the wallpaper names, type, locale availability, and ship/expration dates
    - When creating wallpapers, collections are the main interface used, rather than individual wallpapers
- `WallpaperManager` 
    - Responsible for delegating storage, maintenance of selected wallpapers, and verification of resources
- `WallpaperDataManager` 
    - Responsible for managing the available wallpapers objects, given locale/date/resource availability, for collections
- `WallpaperResourceManager` 
    - Responsible for managing resources for available wallpapers
    - Removes wallpapers saved to disk based on expiry date/local restrictions
- `WallpaperFilePathProtocol`
    - Allows you to get a file path to a specified key under the `wallpapers` folder of the application's documents directory
    - Path is: `.../wallpapers/key-as-folder/key-as-file`
- `WallpaperStorageUtility`
    - Responsible for storing, retrieving, and deleting images to the documents directory.
- `WallpaperNetworkUtility`
    - Responsible for fetching images over the network, if the application doesn't already have those resources, given a specified url
    - At the time of this writing, the user cannot change the URL
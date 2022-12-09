# How does Top Sites (Shortcuts) works?
Top sites are sites that appears at the top of the homepage. They are mostly used as shortcuts for users to quickly access there favourite tiles, or show their most access sites.

## Top sites tiles type
There's currently a total of four different tiles type in Top sites. 
1. Google tile
2. Pinned tiles
3. Sponsored tiles
4. Frecency
Each tile type have precedence on some other type depending on the number of tiles we can show on a device. 

### Top sites layout
The layout of the top sites section can change depending on the device it's shown in. There's two major factor affecting the number of tiles that will show:
- The user preference on the number of rows, which can be set from the settings
- The device screen width. Each tile space has a fixed width, and so we calculate the number of tiles that can fit inside a certain screen width to know how many tiles can show.
When the layout of the homepage is setup and we know how many tiles we can show, we can then go down the path of figuring out which tiles has precedence over which tiles.

### Tiles precedence
#### Google tile
The google tile is always the first tile to show in the section. It shows up as a pinned tile. It will be added if there's enough space to show. It will not be added if there's a greater number of pinned tiles than the number of tiles we can show. Once added, it will continue to be shown until the user decides to remove it (by long pressing on the tile a menu appears which enables the user to do so). The `GoogleTopSiteManager` manages this tile. Google tile has precedence over sponsored tiles and frecency tiles.

#### Pinned tiles
A user can add pinned tiles in it's top sites by visiting a website and selecting "Add to Shortcuts" from the menu. The user can also remove a pinned tile by long pressing the tile and selecting the related action for that. Pinned tiles have precedence over sponsored tiles and frecency tiles.

Pinned tiles data comes from the `TopSitesProvider`. Any tiles that is pinned by the user gets saved inside the `SQLHistory` database. Any time a user removes a tile, it gets removed from that database and so on.

#### Sponsored tiles
Sponsored tiles will show to users by default, but they can turn that feature off in their settings by disabling "Sponsored Shortcuts" under "Shortcuts" in the Homepage settings. There's currently a maximum of 2 sponsored tiles that can show in the section. The number of sponsored tile is experimentable and subject to change. Sponsored tiles can only show if there's enough space remaining after pinned tiles and google tile are accounted for. We can only add the sponsored tile if it's site is not in a pinned tile already. We make this verification using the domain without eTLD (so if `amazon.com` is a pinned tile, `amazon.ca` cannot be shown as a sponsored tile). Sponsored tiles have precedence over frecency tiles. 

Sponsored tiles data comes from the `ContileProvider`, which calls a Mozilla API to get it's sponsored tile data. Once tiles are received, data is cached for an hour.

##### Sponsored tile note
We make sure no sponsored tiles click information appears in the following sections of the homepage:
- Top sites
- Jump back in 
- History Highlights (Recently saved)
This filtering is done through a search parameter, as defined in the `SponsoredContentFilterUtility`. 

#### Frecency tiles
When first installing the application, we have default tiles called `SuggestedSite` that are set depending on the user's local. Once a user start navigating, the rest of the tiles spaces will get populated with every visits of a new website. Each time a user visit a website, the visit gets recorded in the `SQLHistory` database. If a site was already visited, the date of it's last visit will be updated. When we fetch the frecency data from the `SQLHistory` database, we order it by `TODO: Algorithm is defined in SQLHistory under:`
```
private func getFrecencyQuery(limit: Int, params: FrecencyQueryParams) -> (String, Args?) {
```

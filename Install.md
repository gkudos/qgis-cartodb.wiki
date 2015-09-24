## Supported Versions

Minimum QGIS version:  2.4

## Recommended Installation

### From QGIS repositories

* Go to "Plugins" -> "Manage and Install Plugins"

* Settings -> "Show also experimental plugins"

![Settings](https://lh3.googleusercontent.com/nU7sM3poYcwcmBvq6-4YzJONA9W5lzI8Xx-bdKPt5RE=w832-h502-no)

* Search for "CartoDB Plugin" in "Search"

![Search](https://lh3.googleusercontent.com/GwEnvSYLG1jeDYNm2tq3KPSIGz_IDmeyVaHNIVOKdo1I02JefZVQGiZ7b_BFnOdk7lC2hj0u0sAyGl5PR-8tl30o_IUmyHPxtPUmUnYBUjxn9atwp5H-fzJY_IDqIpuBP-FmWIG3JrvFmJhp2e_3t-h9LAmoxlRajNgtvP3NRxcjq8b_CNZWXTUYHrjVv8q2zE_pyJMEqsYkkqHV37l3Rtq1EGB6BoAj4wpeAhvbu4NryhnmdY-l968CxuaYja_mg3qUZF8ZHXw3xtFs31i3je6ya6vf_UIIwnHRGnyw2AqFDDWYVaNKBQCoH9-_IXy2i8bueAevXL9ivxr0hgRWnD7SheyHCGQBfKmoFj4uqJPwr0ZkIVKxfe_KeMrx7oWSBu9TvIS6O9N7sCAmddS5p6-jvUWSp_RLl-ail4wEfGRmD5CgdlKwj_hyUEU-01ymo5U4fmLc2Tx4NmaAC0YPfxXQEed_pdReJAxXQ0nkWkrjttj5BxA3GNihv-6bYf765QPqBlXFgykRjdoU9SLRdBnIUWV4v3qOnrY2Rtqi0mY=w940-h582-no)

* Click "Install Plugin"

## Manual Installation

### From git repository

#### Downloading release code
* Download the code from [here](https://github.com/gkudos/qgis-cartodb/releases/latest)
* Extract from zip file.
* Rename folder to QgisCartoDB
* Copy the plugin folder to $HOME/.qgis2/python/plugins/

#### Cloning repo (for Linux/Mac users)

* Open a terminal.
* Execute:
    * `git clone https://github.com/gkudos/qgis-cartodb.git`
    * `cd qgis-cartodb`
    * `make install`

#### Enabling plugin

* Open QGIS
* Go to "Plugins"=>"Manage and install plugins"
* Click on "Installed" and enable "CartoDB Plugin"

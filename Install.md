## Supported Versions

Minimum QGIS version:  2.4

## Recommended Installation

### From QGIS repositories

* Go to "Plugins" -> "Manage and Install Plugins"

* Settings -> "Show also experimental plugins"

![Settings](https://lh3.googleusercontent.com/nU7sM3poYcwcmBvq6-4YzJONA9W5lzI8Xx-bdKPt5RE=w832-h502-no)

* Search for "CartoDB Plugin" in "Search"

![Search](https://lh3.googleusercontent.com/_MwPU2IsU18KLoS9aU28-16nRAKnEU5z41ggQbDdmys=w936-h551-no)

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

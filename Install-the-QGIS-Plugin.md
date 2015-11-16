
*It is assumed that you already have [QGIS installed](http://www.qgis.org/en/site/forusers/download.html). This documentation is specific to installing the CartoDB plugin for QGIS.*

## Supported Versions

The minimum version of the QGIS plug-in {supported for CartoDB) is version:  2.4

## Recommended Installation

### From the QGIS Plugins Settings

Note: Images are subject to change, based on your version of QGIS. Use these steps as a guide to find and select the plugin settings for CartoDB.

1. From the **Plugins** menu -> *Manage and Install Plugins*

  ![QGIS Plugins Menu](https://drive.google.com/uc?id=0B2KuCkT61LCXakhXTEVQS1JMS0E)

  The Plugins Settings dialog box opens.

2. From the **Settings** section, select the *Show also experimental plugins* checkbox

  ![Show Experimental Plugins option](https://drive.google.com/uc?id=0B2KuCkT61LCXbS1CbU92Rjlxazg)

3. Switch to the **ALL** section and type _CartoDB Plugin_ in the Search input field
 
   ![Search for CartoDB](https://drive.google.com/uc?id=0B2KuCkT61LCXUW9ReVNUc3lwQTA)

4. Click _Install Plugin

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
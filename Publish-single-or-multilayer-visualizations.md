
You can create single or multilayers CartoDB visualizations  from QGIS

## Supported Styles

* Styles: Single symbol, categorized and graduated.
* Simple fill.
* Borders style: (solid line, no pen, dash line, dot line, dash dot line and dash dot dot line).
* Simple lines.
* Line and border join styles: (bevel, miter and round).
* Line and border line width.
* Simple markers: (fill, size, outline width).
* Layer transparency.
* Feature blending mode.

## Tutorial: Create a Single layer Visualization

In the following example we are going to publish a  visualization using categorized styling.

### Add CartoDB layer

* Click "Add CartoDB Layer" from From QgisCartoDB's Toolbar

![Add CartoDB Layer](https://lh3.googleusercontent.com/I4m-bLrEOOUkJpzl7o8IV56IJqkGa7KIVXpYd32asuA=w341-h92-no)

* Select one of the layers from your CartoDB account.  In the following example "world_borders" is selected

![Select layer](https://lh3.googleusercontent.com/WUK6e_aICW9XtJiLMj61h-e7NbQEUk4p5c-J_J4pqS8=w577-h462-no)

* QgisCartoDB automatically downloads the dataset from CartoDB and adds a new layer to your Qgis Project:

![New layer](https://lh3.googleusercontent.com/595Nfi8dY31QZIOl5HZBcNLllMnubdVuUcJxUX7wnhg=w786-h613-no)

### Styling

* You can use QGIS to apply different types of symbology to the underlying data. In this tutorial, we will explore some basics of styling. Right click on the layer and choose ‘Properties’.


![Layer Properties](https://lh3.googleusercontent.com/PeI4WAB_cGV2-CaGjMOABnUlySra_od2LNuFkmSeA9c=w826-h448-no)

* The various styling options are located in the ‘Style’ tab of the Properties dialog.


![Style](https://lh3.googleusercontent.com/uKSBANTAy7EEqLjHTQeNmBeRqQ-Du_p66ftim-YZN0Q=w830-h453-no)

* Click on the drop-down button inthe Style dialog, you will see there are four options available. Select Categorized.  Select the column "subregion" and the color ramp of your preference.  You can also change layer transparency


![Categorized](https://lh3.googleusercontent.com/g5PvwbHFiLqXcbGM8-sYf6Av4A4-Tw_kjnTOXAQShiM=w829-h584-no)


* Click apply or ok.  You will see different countries appearing in different colors according to the  "subregion" attribute.


![Styling](https://lh3.googleusercontent.com/PfUP3IvIP2b9UH5yTLltXSBQAwlQs-pQvGEk83DE6BU=w793-h613-no)

### Publish map on CartoDB

* From QgisCartoDB toolbox select "Create New Map"

![Create new map](https://lh3.googleusercontent.com/A4D_2UJnHhk1TrqxW7vxrbRMML5Uly62O-znd-kcxDs=w315-h88-no)

* Type the title for your map and add move the layer "world_borders" from "available layers" to "Map Layers". Then Click "Create".

![Create map dialog](https://lh3.googleusercontent.com/0n6uAns1hn6uJpaj2yi4c4egJ1x_ZWvI-94z2XLx-8E=w809-h470-no)

* You will see the message "Map Created" after publishing process is completed.

![Map Creation ok](https://lh3.googleusercontent.com/_u0IJ1_GDLdAp4y94aupuM7DB_e9IYgh_x_p6YJM6HY=w826-h448-no)

* You will find the new map on your CartoDB account.  
(By default your map is created using the privacy option "With link").  


![New Map on CartoDB](https://lh3.googleusercontent.com/Y5mEzmDPG0_IWiNGHgNaPp7NvXIcDc9LWdbxX7ENzvU=w756-h531-no)

* You can upload map settings using CartoDB Editor

![CartoDB Editor](https://lh3.googleusercontent.com/czVZwd6So0G-iz1mHNRnTh6tY9vAP5Lpbf_jCHvC0j0=w536-h659-no)

* Done! Your new map is available on the web.  (You can get the link or embed code using the "publish" button of CartoDB Editor)



![CartoDB Editor](https://lh3.googleusercontent.com/iddwdx7LI-RxuH4tfzQa7ziaB3bniHU4qocEBji0TAQ=w979-h550-no)

* Our Final Map

<iframe width="100%" height="520" frameborder="0" src="https://gkudos.cartodb.com/u/gkudostest/viz/e67ad632-3ae7-11e5-958d-0e9d821ea90d/embed_map" allowfullscreen webkitallowfullscreen mozallowfullscreen oallowfullscreen msallowfullscreen></iframe>




![Public Map](https://lh3.googleusercontent.com/3_VCAUu3q1N2Y5-0bmCQ2T-PqLi4tMR5PsSytQ7S93Y=w809-h613-no)


![Alt text](/path/to/img.jpg)

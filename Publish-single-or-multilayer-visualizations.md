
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

### Publish visualization on CartoDB

![Alt text](/path/to/img.jpg)

![Alt text](/path/to/img.jpg)

![Alt text](/path/to/img.jpg)

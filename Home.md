Welcome to 'Improving OpenStreetMap with JOSM'

## What you will need

* A Windows or Mac computer that is connected to the internet
* A mouse (not technically required but very, very convenient)
* An OpenStreetMap account
* Some experience editing OpenStreetMap on osm.org

## What is JOSM

JOSM stands for Java OpenStreetMap Editor. (I don't know what happened to the 'E'.) It is a desktop program to edit OpenStreetMap. Editing with JOSM is in some ways similar to editing OSM on the web site, but JOSM offers more advanced features. This comes at a cost: JOSM is harder to learn. Fear not, we will take the first steps today!

## Downloading and installing

JOSM requires Java to run. https://java.com/ has information on how to get Java.

You can download JOSM itself from https://josm.openstreetmap.de/. There are downloads for Windows and Mac, as well as some more detailed instructions for each platform.

--> Launch JOSM

When you launch JOSM for the first time, you will see a window much like this:

![](https://user-images.githubusercontent.com/120452/49471970-85340200-f7cb-11e8-9fd8-761522d0c754.png)

If you've edited OSM on the osm.org web site before, you may feel a little lost. Unlike the web editor iD, JOSM  needs you to download some OSM map data first, before you can edit. So let's do that right now.

## Downloading some OpenStreetMap data

--> Click the 'Download' button (third from the left, with the green arrow pointing down)

Clicking on the Download button reveals the download window. It has a map that you can scroll and zoom exactly like on osm.org. 

![](https://user-images.githubusercontent.com/120452/49472637-2d969600-f7cd-11e8-8c30-c8a14466d586.png)

If you hold the left mouse button, you can draw a box on the map, to indicate the part of the map you want to download. JOSM can only download small bits at a time, so you need to zoom in a fair amount. If your box is too large, it will tell you so.

--> Select an area you want to edit and click 'Download'

JOSM will now download the map data from OSM.

## Finding your way around

Once the data is downloaded, it is rendered on the JOSM map.

![](https://user-images.githubusercontent.com/120452/49472855-b9a8bd80-f7cd-11e8-9556-651419ed4a01.png)

Next to the map, you will see a group of small windows ('panels') on the right. These show you information about the downloaded map data and the individual elements (nodes, ways, relations) in that data.

You can move around the map in the following ways:

* Turn the scroll wheel to zoom in and out
* Hold the right mouse button and move to pan the map
* Click the left button on an element to select it

--> Take some time to get familiar with moving around the map.

Here are a couple of things you will notice as you move around.

If you move outside the area with data you downloaded, JOSM shows that area as hatched. If you want to edit in that area, you should repeat the process to download data for that area before editing.

When you select an element, it will turn red in color. You will see some information appear on the right. The most important are the tags. For example, if you select a road, it may show `highway` as a key and `primary` as a value. (We will write this as `highway=primary`.)

![](https://user-images.githubusercontent.com/120452/49473889-7b60cd80-f7d0-11e8-9b3e-8ecafefe9814.png)

Unlike on the web editor, there is no background imagery. We need to add it first. Selecting the 'Imagery' menu will reveal a list of sources we can choose from.

![](https://user-images.githubusercontent.com/120452/49474035-e3171880-f7d0-11e8-9708-541948595d84.png)

--> Open the 'Imagery' menu and select 'Bing aerial imagery'.

Ahh, much better!

Now, let's make our first edit.

## Your First Edit

[Follow this link](https://josm.openstreetmap.de/wiki/Introduction) for the guide to your first edit!

## Uploading

See [here](### Logging in to OpenStreetMap

See [here](https://www.mapbox.com/mapping/getting-started/) for instructions on how to log in to OSM and upload your first edit.
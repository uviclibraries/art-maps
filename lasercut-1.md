---
layout: default
title: 1-Select Topography
nav_order: 3
parent: Laser Cut Art Maps
customjs: http://code.jquery.com/jquery-1.4.2.min.js
---
# Select topography 

<img src="images/artmaps-lasercut-topo-1.png" style="float:right;width:400px;padding-left:2%;" alt="Topo Maps landing page">

This section of the workshop teaches you how to use a free online mapping tool called **Topo Maps** to do the following:  

1. select a geographic feature, or topography, you want to laser cut
2. use Inkscape to prepare an output image file to laser cut at the [Digital Scholarship Commons](https://www.uvic.ca/library/visit-and-contact/mearns-mcpherson-library/digital-scholarship-commons/index.php)

But first, we wil start with an overview of the process... 

## Introduction

Topo Maps is an online map service and interface, like Google Maps.  

Topo Maps is free to use, and it seems to be maintained by one developer. We find that some of its features work better than others. Thankfully, one thing it does well is customized [contour lines](https://simple.wikipedia.org/wiki/Contour_line). We will use these contour lines to trace outlines of the feautres we want to laser cut. 

The **overall process** is to select some area of the map you want to laser cut, then make an image of that selection. Then, we import that map image into Inkscape—a free image editing program. In Inkscape, we prepare that image so it can be sent to the DSC for laser cutting. 

Let's get started...

## Steps to select and export topography from Topo Maps


<script>  

    function toggle(input) {
        var x = document.getElementById(input);
        if (x.style.display === "none") {
            x.style.display = "block";
        } else {
            x.style.display = "none";
        }
    }
</script>

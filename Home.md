![a 3D printed tactile graphic](https://github.com/tactile-graphics/guides/blob/main/3d-printing/wiki_photos/polar.png)

Welcome to the tactile graphics wiki! If you're looking for instructions on how to 3d print tactile diagrams, you've come to the right place. This wiki contains research and materials relating to generating single layer 3D prints for blind and VI readers. Feel free to contribute and join our [slack channel](https://tactilegraphicsgroup.slack.com/)! Everything here is licensed open source, even though you are not required to, please include a link or citation to our wiki or GitHub page if you use any of our work and contribute your results back to the project.

# Walk Throughs

* [How to print tactile diagrams](how-to-print-tactile-diagrams)
* [Simulink model to 3d printed tactile diagram](https://github.com/tactile-graphics/3d-printing-tools/blob/main/doc/examples/simulink/print-from-simulink-example.md)
* [PDF to 3d printed tactile diagram](https://github.com/tactile-graphics/3d-printing-tools/blob/main/doc/examples/pdf/print-from-pdf.md)

# Tips and Tricks

* [Printing Tips](https://github.com/tactile-graphics/3d-printing-tools/blob/main/doc/printing-tips.md)
* [Design considerations for creating a tactile-graphic diagram](https://github.com/tactile-graphics/guides/wiki/Design-Considerations)
* [Adding Braille to tactile graphics](https://github.com/tactile-graphics/guides/wiki/Manually-Adding-Braille-to-3D-Printed-Tactile-Graphics)

# Resources

## Tactile Graphics Standards

* [BANA standards for tactile graphic](http://www.brailleauthority.org/tg/web-manual/index.html) see [Best practices for creating a tactile-graphic diagram](https://github.com/tactile-graphics/guides/wiki/Design-Considerations) under the Tips and Tricks section of the wiki for an indepth discussion and distillation of the aforementioned.
* [BANA standards for braille sizing and spacing](http://www.brailleauthority.org/sizespacingofbraille/) 

## Printing Tools
* TODO: List other resources (e.g., organizations, examples, guides) here. 

# Background information

## Why 3D print tactile graphics?
Currently, tactile graphics can be produced uniformly with one of several methods: micro-encapsulated (swell) paper, embossing and vacuum forming machines. While each method has a set of unique advantages and disadvantages, they all have two things in common, they are costly and specialized. Each machine is designated for making tactile graphics or embossed materials and cost anywhere from $1,394.99 for a [Swell paper forming machine](https://americanthermoform.com/product/swell-form-graphics-ii-machine/) with each graphic costing [$1.25 to $2.46](https://americanthermoform.com/product/swell-touch-paper/)  to more than $4000 for a [new embosser](https://www.aph.org/product/pageblaster/). Currently, one can purchase a 3D printer for less than $250 [online](https://www.amazon.com/Pro-Removable-Certified-8-66x8-66x9-84in-220x220x250mm/dp/B07GYRQVYV/ref=sr_1_1_sspa?crid=29W3OLB700V61&keywords=creality+ender+3+pro&qid=1644025514&sprefix=creality+ender%2Caps%2C131&sr=8-1-spons&psc=1&smid=A2ALB3RMNIRLH8&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzQzdPTVk5RU85NEkyJmVuY3J5cHRlZElkPUEwMzE1ODA1M1NXWjQ3S1dONzZRTyZlbmNyeXB0ZWRBZElkPUExMDQ0OTgwMUY5MzQ2VDAwT1IwRSZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=) as well, 3D printers are already being utilized for a variety of different tasks in most modern academic environments and many professional environments. As 3D printers have become cheaper and more widespread, it is important to begin exploring them as a viable alternative to costly embossers and swell paper heating equipment. 

There has been exploration into 3D printing objects for blind and VI readers, however these objects are multilayered and usually take a large amount of time and plastic to produce. Using a paper substrate and single layer printing technique, we cut the cost and time to less than 5 cents and 1 hour with most graphics taking less than 10 minutes and costing less than 1 cent. As well, using a single layer technique does not require 3D design skills. When we specify 3D printed tactile graphics we are referring to single layer prints not 3D printed objects.

3D printed tactile graphics also allow for more design opportunities than embossed or swell graphics. One is not limited to certain line/area widths or colors. Theoretically, any color of plastic could be printed on any color of paper in any shape or size. This allows for tactile graphics to be made for students who are still using their vision to access learning media. 

Preliminary testing has also demonstrated that 3D printed tactile graphics have just as good if not better longevity than swell paper and embossed graphics. Using the information contained in this wiki, one can 3D print a tactile graphic that adheres strongly on paper and does not come off even after repeated use and flexing.

## Project Goals
* Determine efficient and user friendly process to generate tactile graphics for 3d printing 
  * Limit design tools to current tactile graphics toolset so user does not need to know how to design 3d models and can get by with minimal understanding of 3d printing
* Determine robust 3D printer slicer settings for tactile graphic and braille generation 
* Determine design parameters and best practices for 3D printed tactile graphics. 
* Explore and collect feedback on pros and cons of 3D printed tactile graphic generation in comparison to current most used methods (swell paper and embossed tactile graphics)

## About Us
Chris Correll - assistive technology teacher at Texas School for the Blind and Visually Impaired, maker [@correll_design](https://www.instagram.com/correlldesign/), and [electrical engineer](https://github.com/funkonaut)

Tyler Smith - research scientist at [Adventium Labs](https://www.adventiumlabs.com/team-member/tyler-d-smith), [author](https://www.smithdtyler.com/), snowboarder, and mountain biker. Github [smithdtyler](https://github.com/smithdtyler). 

Jim Allan - Accessibility Coordinator, former teacher, Space Camp (SCIVIS) attender (25+ years), tinkerer.

Todd Carpenter - chief engineer at [Adventium Labs](https://www.adventiumlabs.com/team-member/todd-carpenter), rockets, and [horses](https://www.youtube.com/channel/UCunm6nYY11ny6nKW_GwJrSg)

Wesley Callahan - [3D printer guru](https://www.instagram.com/taprootprinting/)

Craig E Moore

Sue O'Brien

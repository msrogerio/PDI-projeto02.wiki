# Project 1 - PDI <br>

(1) Define and Formalize <br>
Implement a 'halftone' algorithm using a Thresholding technique to do it in a simple way. 
Apply to a grayscale image. <br>
(2) Set the shading correction for an image. <br>
Apply Shading Repair to an Image. <br>
Image: **tungsten_filament_shaded.tif**; default: **tungsten_sensor_shading.tif** <br>
(3) Apply the difference operation of two images.<br>
Image: **angiography_mask_image.tif**; image: **angiography_live_ image.tif**<br>
(4) Define ROI (Region of Interest)<br>
Highlight an image ROI.

--
### Installation:
OCTAVE installation followed the official documentation for the tool using the MacOs brew package manager (https://wiki.octave.org/Octave_for_macOS)
For this work it was necessary to install the following packages: “To install a package, use the pkg command from the Octave prompt by typing: `pkg install -forge package_name`, where package_name is the name of the package you want to install.” (https://octave.sourceforge.io/)
<br>
Image -> for using the imresize function. <br>
After installation Octave requires loading the newly installed package. Run the `pkg load name_package` command *

--
### Functions used:
`close all` - closes all figures whose handles are visible. <br>
`clear` - removes all variables from the current workspace, releasing them from system memory. <br>
`clc` - Clear Command Window. <br>
`imread` - Read image from graphics file. <br>
`imresize` - Resize image. <br>
`imshow` - Display image. <br>
`figure` - Create figure window. <br>

--
### Useful commands:
Launching Octave on the Mac termina <br>
`octave --gui` <br>
Generation of the html report: <br>
`publish(“name_project.m”)` <br>
To assign functions, commands or artistic operations at each point in a vector. <br>
`.` <br> 
So as not to display the attributes of the operations in the output window. <br>
`;` <br>
Repetition structure and end of repetition structure, respectively. <br>
`for` | `endfor` <br>
Conditional structure and end of conditional structure, respectively. <br>
`if` | `elseif` | `endif` <br>

--
### References:
GONZALEZ, R. C., WOODS, R. E. Processamento de Imagens Digitais. Editora Edgard Blucher, ISBN São Paulo, 2000.<br>
Halftone, 2021. Disponível em: <https://en.wikipedia.org/wiki/Halftone>. Acesso  em: 25 de abr. de 2021. <br>
Support MathWorks, 2021. Disponível em: <https://www.mathworks.com/help/>. Acesso  em: 25 de abr. de 2021. <br>
Installation Packages, 2021. Disponível em: https://octave.sourceforge.io/. Acesso em: 10 de abr. de 2021. <br>



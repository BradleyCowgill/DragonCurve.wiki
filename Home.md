
***
# Dragon Curve Fractal Generator

This Python program generates and displays the nth iteration of the dragon curve fractal. The algorithm used is constructive on previous iterations, so while there may be faster ways to achieve the same final result, this program provides a unique and interesting method to create the fractal.

## What is the Dragon Curve?

The Dragon Curve is a mathematical fractal that is created from the simple act of repeatedly folding a piece of paper in half over itself. Each time the paper is folded in half (each iteration), the paper can be unraveled to see "peaks" and "valleys". From such a simple premise emerges a beautiful and seemingly chaotic pattern. This pattern is easiest to visualize when the fold crease angles are set to 90 degrees. The four images below show unique iterations of the Dragon Curve.

<p align="center">
  <img src="https://user-images.githubusercontent.com/113398737/220555965-bea87445-a17a-468b-9a2f-d402009ffb05.png" width="440" height="330" />
  <img src="https://user-images.githubusercontent.com/113398737/220556022-8b4b293d-f4f7-4ed1-9a8f-c19992194231.png" width="440" height="330" />
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/113398737/220556028-e870d4ee-fd21-41d1-9be4-49798ba4ecd3.png" width="440" height="330" />
  <img src="https://user-images.githubusercontent.com/113398737/220553333-2a3b0a36-bff8-4107-bb32-88d671230d62.png" width="440" height="330" />
</p>

Please see Brady Haran and Rob Eastaway's video below to learn more about the Dragon Curve:

https://youtu.be/wCyC-K_PnRY 

## Getting Started

To run the program, simply clone the repository and run the code in Python. The following libraries are not included with Python and will need to be installed and imported when trying to run DragonCurve.py:

 - Numpy
 - Matplotlib

Alternatively, the DragonCurve.exe can be ran with no dependencies.

## Usage

Upon running the program, the user will be prompted to input an integer value for the desired iteration number. The program will then generate the fractal based on this input and display the resulting plot. The console will also output the peak and valley pattern in text format to the console window. The Matplotlib plot can be used to zoom in on curve, which becomes interesting at larger iterations. When finished looking at the visualizations, the user can close the Matplotlib window and press enter within the console window to end the program.

Note that for very large iteration numbers (greater than 18), processing times may be considerable on some computers due to the exponential nature of the fractal.

This program was coded with Python 3.11 (64-bit) and may have compatibility issues with older versions.

## Contributing

Contributions are welcome and encouraged. Please feel free to submit a pull request if you have suggestions for improving the code. Any questions can be sent to bradleyjcowgill@gmail.com
***

***
> 
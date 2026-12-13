
## Polynomial?
 
You can adjust the gravity (SG) from an iSPINDEL, TILT or RAPT Pill with a polynomial. Enter it under **eHydrometer repeating** on the FermentCUBE settings page.
 
**A basic offset.** To add 3 points to the gravity, use:
 
```
1*sg+0.003
```
 
**Correcting for temperature during a cold crash.** If your eHydrometer is affected by temperature when you cold crash, you can add a temperature correction:
 
```
1*sg - (0.00015*(temp-20))
```
 
At 10 °C during the cold crash, this adds 1.5 SG points (0.0015).
 
**iSPINDEL with the data format "1.041".** If you use an iSPINDEL with the data format "1.041" (decimals in the polynomial calculation), use these instead:
 
```
1000*sg
1000*sg + 3
1000*sg - (0.15*(temp-20))
```
 
These are the same three as above: no correction, an offset of 3 points, and the temperature correction.
 
## Higher precision with your own polynomial
 
You can get higher precision by following a brew and taking SG samples all the way through, then turning these data into a better polynomial.
 
![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/4966c842-4205-4601-bf8e-62f76c25c4ef)
 
In the dataset above (picture), hydrometer samples are compared with the gravity (SG) the RAPT Pill reported, and from that a polynomial can be derived. In this case a 3rd degree polynomial fits better than a 2nd degree one, judged by the R value.
 
When you enter this polynomial in the settings (max. 200 characters), write it like this:
 
```
225.59 * sg * sg * sg - 691.88 * sg * sg + 708.17 * sg - 240.88
```
 
The Excel file to do this can be downloaded here:
 
[Excel sheet polynomial](https://iblopper.bubble-logger.com/download/3023/?tmstv=1684159824)
 

Loading data shall be done as follow:

    * Right click on the ROM component and click Load Image.
    * The image you want to load is a raw file (format described below).

The raw file's format is specific. The first line has to be "v2.0 raw" then the file can be completed with hexadecimal data corresponding to your code. In addition, the number of byte per "chunk" must correspond to the ROM's data bus size. This is one example for 16 bits width data bus memory ROM:
```bash
v2.0 raw
#Commentary line
e002 0000 0000 0000 2201 2303 189a 3b01             `
d1fc 46c0 46c0 46c0 46c0 46c0
```
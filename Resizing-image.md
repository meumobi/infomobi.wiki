## Image Pipes
### Src
Keeping aspect ratio
```html 
<img [src]="url | imgServerUrly"/>
```
Keeping aspect ratio, changing width (512 on this example)
```html 
<img [src]="url | imgServerUrly: 512" >
```
Updating width (512 on this example) and change de aspect to square
```html 
<img [src]="url | imgServerUrly: 512: 'square'" >
```
### Srcset
Keeping aspect ratio
```html 
<img [srcset]="url | imgServerSrcsettify"/>
```
Changing the aspect to square
```html 
<img [src]="url | imgServerUrly: 512: 'square'" >
```

## Server
To run the imageflow server
```bash
cargo run --bin imageflow_server start --port 39876 --data-dir=./imageflow_data --mount /meumobi/:ir4_http:https:://meumobi.com/uploads/ --mount /firebase/:ir4_http:https:://infomobi.page.link/
```
## Basic commands
Based on official [docs](https://imageresizing.net/docs/basics).  
You can set bounds for an image with the width and/or height commands. How those bounds are interpreted is determined by the mode command. If only width or height is specified, aspect ratio is maintained.

### Resizing modes

Scale=down|both|canvas

By default, images are not enlarged - the image stays its original size if you request a larger size.

To allow both reduction and enlargement, use scale=both. Image enlargement causes blurriness and should be avoided. scale=canvas is another option. The image never gets upscaled, but the canvas is expanded to fill the desired area.

### Alignment

Anchor=bottomright.
Valid values are topleft, topcenter, topright, middleleft, middlecenter, middleright, bottomleft, bottomcenter, and bottomright.

### Formats & compression

Set format=jpg, format=gif, or format=png to force a particular output format. By default, the original format (or the closest match) is used; however, you can convert any format file to any other file.  
Adjust jpeg compression with the quality=0..100 command. The default is 90, an excellent tradeoff between size and perfection.

0: 5: 10: 20: 30: 40: 50: 60: 70: 80: 85: 90: 95: 100: 

### Background color
Transparent padding is added (when required) for PNGs and GIFs, but jpegs don't support transparency.
Add bgcolor=name or bgcolor=33ddff to set the background (matte) color. Named colors and hex values supported.

### Cropping

The URL syntax for cropping is &crop=x1,y1,x2,y2. The coordinates are relative to the top-left corner of the original image - if they are positive values.

If X2 or Y2 are 0 or less, they are relative to the bottom-right corner. This allows easy trimming without knowing the size of the image.

For example, crop=0,0,0,0 leaves the image uncropped. crop=10,10,-10,-10 removes 10 pixels from all edges of the image.

In addition, you can specify cropxunits and cropyunits. Setting them to 100 allows you to crop by percentage. Example which crops 10% off each edge: ?cropxunits=100&cropyunits=100&crop=10,10,90,90. Setting them to the width/height of the display image allows you to crop in display coordinates, without needing to know the original size of the image.
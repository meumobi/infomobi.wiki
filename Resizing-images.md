## Use cases

Sizes were chosen based on Facebook and Twitter (web/mobile); 

- Contact profile image (contact-profile.picture):
  - Source
     - Host: firebase;
     - Format: jpg, png;
     - Aspect: any
  - Screens:
     - TV, Contact list, Live (avatar);
     - User Details (high-resolution);
  - Recommended:
     - Aspect: square;
     - Avatar: 160x160 
     - High-resolution: min400x400 max960x960;

- Comment picture (comment.picture):
  - Source
     - Host: firebase;
     - Format: jpg, png;
     - Aspect: any
  - Screens:
     - TV (high-resolution);
     - Live comments with and without zoom;
  - Recommended:
     - Live comments without zoom:
       - Aspect: 1.5;
       - Resolution: 600x400;
     - Live comments with zoom:
       - Aspect: original;
       - Resolution: min900x900 max1200x1200;
     - TV:
       - Aspect: original;
       - Resolution: min900x900 max1200x1200;

- Item images (items.images):
  - Source
     - Host: meumobi;
     - Format: jpg, png;
     - Aspect: any
  - Screens:
     - TV (high-resolution);
     - Post-details gallery;
  - Recommended:
     - Post-details without zoom:
       - Aspect: 1.5;
       - Resolution: 600x400;
     - Post-details with zoom:
       - Aspect: original;
       - Resolution: min900x900 max1200x1200;
     - TV:
       - Aspect: 4x3;
       - Resolution: min1280x960 max1440x1080;

- Items thumbnails (item.thumbnails):
  - Source
     - Host: meumobi;
     - Format: jpg, png;
     - Sizes:
       - '80x60', '80x80', '139x139', '314x220'
  - Screens:
     - Post-list;
  - Recommended:
     - Post-list:
       - Resolution: 314x220;

- Medias thumbnails(item.medias.thumbnails):
  - Source
     - Host: meumobi;
     - Format: jpg, png;
     - Sizes:
       - Youtube: 480x360;
       - PDF: any;
  - Screens:
     - Post-details;
  - Recommended:
     - Post-details:
       - Resolution: 314x220;



 


## Image Pipes
### Src
- Keeping aspect ratio: comments/message, post-details images
```html 
<img [src]="url | imgServerUrly"/>
```
https://imageflow.meumobi.com/firebase/zMci

- Keeping aspect ratio, changing width (512 on this example)
```html 
<img [src]="url | imgServerUrly: 512" >
```
https://imageflow.meumobi.com/firebase/zMci?width=512

- Updating width and change de aspect to square: profile images (512 headline, 1024 desk/user details)
```html 
<img [src]="url | imgServerUrly: 512: 'square'" >
```
https://imageflow.meumobi.com/firebase/zMci?width=512&height=512&mode=crop
### Srcset
- Keeping aspect ratio: comments/message, post-details, tv gallery images
```html 
<img [srcset]="url | imgServerSrcsettify"/>
```
sizes = [2048, 1024, 800]  
https://imageflow.meumobi.com/firebase/zMci?width=[size]  
- Changing the aspect to square
```html 
<img [src]="url | imgServerSrcsettify: 'square'" >
```
sizes = [2048, 1024, 800]  
https://imageflow.meumobi.com/firebase/zMci?width=[size]&[height]&mode=crop
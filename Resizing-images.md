## Use cases

Sizes were chosen based on Facebook and Twitter (web/mobile); 

> Details benchmark (screenshots, sizes of img, etc.)

### Contact profile image (contact-profile.picture)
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
    [https://imageflow.meumobi.com/firebase/GNcF?width=160&height=160&mode=crop](https://imageflow.meumobi.com/firebase/GNcF?width=160&height=160&mode=crop)
     - High-resolution: min400x400 max960x960;  
    [https://imageflow.meumobi.com/firebase/GNcF?width=400&height=400&mode=crop](https://imageflow.meumobi.com/firebase/GNcF?width=400&height=400&mode=crop)

### Comment picture (comment.picture):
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
       [https://imageflow.meumobi.com/firebase/GNcF?width=600&height=400&mode=crop](https://imageflow.meumobi.com/firebase/GNcF?width=600&height=400&mode=crop)
     - Live comments with zoom:
       - Aspect: original;
       - Resolution: min900x900 max1200x1200;  
       [https://imageflow.meumobi.com/firebase/GNcF?width=900](https://imageflow.meumobi.com/firebase/GNcF?width=900)
     - TV:
       - Aspect: 1.5;
       - Resolution: min900x600 max1200x800;  
       [https://imageflow.meumobi.com/firebase/GNcF?width=900&height=600&mode=crop](https://imageflow.meumobi.com/firebase/GNcF?width=900&height=600&mode=crop)

### Item images (items.images):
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
       [https://imageflow.meumobi.com/firebase/GNcF?width=600&height=400&mode=crop](https://imageflow.meumobi.com/firebase/GNcF?width=600&height=400&mode=crop)
     - Post-details with zoom:
       - Aspect: original;
       - Resolution: min900x900 max1200x1200;  
       [https://imageflow.meumobi.com/firebase/GNcF?width=900](https://imageflow.meumobi.com/firebase/GNcF?width=900)
     - TV:
       - Aspect: 1.5;
       - Resolution: min1200x900 max1440x960;  
       [https://imageflow.meumobi.com/firebase/GNcF?width=1440&height=960&mode=crop](https://imageflow.meumobi.com/firebase/GNcF?width=1440&height=960&mode=crop)

### Items thumbnails (item.thumbnails):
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

### Medias thumbnails(item.medias.thumbnails):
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

### File upload

![File provider](https://www.evernote.com/l/APWNpvBXtvxCSJ0r8puVW9wCWhIta2D2a08B/image.png)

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
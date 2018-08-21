## Use cases
- Contact profile image:
  - Source
     - Host: firebase;
     - Format: jpg, png;
     - Aspect: any
  - Screens:
     - TV, Contact list, Live (avatar);
     - User Details (hires);
  - Recommended:
     - Aspect: square;
     - Avatar: 160x160; (based on facebook and twitter);
     - Hires: min400x400 max960x960 (based on facebook and twitter);







- Item.images
  - Source
     - Host: meumobi;
     - Size (resolution): 
     - Format: gif, jpg, png, webp
  - Used on screens: 
     - Web & App: post (), post-details
     - App: push ()
     - Tv: tv (width: 50%, … x … px)
  - Recommended sizes:
...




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
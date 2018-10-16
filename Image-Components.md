## img-avatar
```html
<img-avatar [src]=""></img-avatar>
```
- src
  - from:  https://infomobi.page.link/[imgName]
  - to:  https://imageflow.meumobi.com/firebase/[imgName]?width=160&height=160&mode=crop&scale=both&format=jpg

###  Used on

- anniversaries component;  
![anniversaries](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/f8794313-e959-46a1-840a-da0568e23d77/image.png)
- message component;  
![message](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/5795a264-203b-4a73-8b05-0f14e8a333e5/image.png)
- contact-headline component;  
![contact](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/a935da56-157c-46d4-b7da-d8a72a6b1561/image.png)


### References:
  - twitter (avatar): thumbnail 200x200, raw 400x400;
  - facebook - mobile (avatar): thumb 50x50, raw/retail 320x320;
  - facebook - desktop (avatar): thumb 160x160, raw 960x960;

### Recommendation:
  - resolution: 160x160;
  - aspect: square;

### Use cases

#### contact-profile.picture
- source:
  - host: firebase;
  - format: jpg, png;
  - aspect: any;


## img-profile
```html
<img-profile [src]=""></img-profile>
```
- src
  - from:  https://infomobi.page.link/[imgName]
  - to:  https://imageflow.meumobi.com/firebase/[imgName]?width=400&height=400&mode=crop&scale=both&format=jpg

- srcset
  - from:  https://infomobi.page.link/[imgName]
  - to:  
    https://imageflow.meumobi.com/firebase/[imgName]?width=400&height=400&mode=crop&scale=both&format=jpg 800w
    https://imageflow.meumobi.com/firebase/[imgName]?width=600&height=600&mode=crop&scale=both&format=jpg 1024w
    https://imageflow.meumobi.com/firebase/[imgName]?width=800&height=800&mode=crop&scale=both&format=jpg 2048w

###  Used on

- user-details component;  
![user-details](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/d1064b9c-5e68-429f-b6f0-03cc54f04ed6/image.png)
- desk-details component;  

### References:
  - twitter (avatar): thumbnail 200x200, raw 400x400;
  - facebook - mobile (avatar): thumb 50x50, raw/retail 320x320;
  - facebook - desktop (avatar): thumb 160x160, raw 960x960;

### Recommendation:
  - resolution: 160x160;
  - aspect: square;

### Use cases

#### contact-profile.picture
- source:
  - host: firebase;
  - format: jpg, png;
  - aspect: any;


## img-content
```html
<img-content [src]=""></img-content>
```
- src
  - from:  https://infomobi.page.link/[imgName]
  - to:  https://imageflow.meumobi.com/firebase/[imgName]?width=600&height=400&mode=crop&scale=both&format=jpg

- srcset
  - from:  https://infomobi.page.link/[imgName]
  - to:  
    https://imageflow.meumobi.com/firebase/[imgName]?width=600&height=400&mode=crop&scale=both&format=jpg 800w
    https://imageflow.meumobi.com/firebase/[imgName]?width=900&height=600&mode=crop&scale=both&format=jpg 1024w
    https://imageflow.meumobi.com/firebase/[imgName]?width=1200&height=800&mode=crop&scale=both&format=jpg 2048w

###  Used on

- anniversaries component;  
![anniversaries](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/f00824bf-cfa0-4c65-92a0-d595208b6c24/image.png)
- message component;  
![message](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/435b7163-9d88-422e-b184-d17a46293ef2/image.png)
- articles component;
- polls component;  
![polls and articles](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/9b6fb9c2-34c1-46ec-ad59-49577484f306/image.png)
- article-details page;  
![article-details](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/cce04974-e4c4-4387-85f0-6aebbbd06bcc/image.png)

### References:
- twitter - mobile (image): timeline 600x400, zoom raw
- twitter - desktop (image): timeline 900x600, zoom raw
- facebook - mobile (image): timeline 375w, zoom raw
- facebook - desktop (image): timeline 500w, zoom raw

### Recommendation:
  - resolution: small 600x400, medium 900x600, large 1200x800;
  - aspect: 1.5;

### Use cases

#### comment.picture
- source:
  - host: firebase;
  - format: jpg, png;
  - aspect: any;

#### items.images
- source:
  - host: meumobi;
  - format: jpg, png;
  - aspect: any;

#### items.thumbnails
- source:
  - host: meumobi;
  - format: jpg, png;
  - aspect: any;

## img-thumbnail
```html
<img-thumbnail [src]=""></img-thumbnail>
```
- src
  - from:  https://infomobi.page.link/[imgName]
  - to:  https://imageflow.meumobi.com/firebase/[imgName]?width=200&height=200&mode=crop&scale=both&format=jpg

###  Used on

- medium-details component;  
![medium-details](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/86ff8679-aa4c-4222-bce3-cf06b6599f2f/image.png)
- user-form page;
- desk-form page;  
![user/desk form page](https://www.evernote.com/shard/s684/sh/a70c6f88-3acc-40e6-93df-3606c709936d/0048c647f0c87b8ff4b9193013b6f731/res/08775b96-f06d-496a-a733-5c74df853939/image.png)

### References:
  - twitter (avatar): thumbnail 200x200, raw 400x400;
  - facebook - mobile (avatar): thumb 50x50, raw/retail 320x320;
  - facebook - desktop (avatar): thumb 160x160, raw 960x960;

### Recommendation:
  - resolution: 200x200;
  - aspect: square;

### Use cases

#### items.medias.thumbnails
- source:
  - host: meumobi;
  - format: jpg, png;
  - aspect: any;

#### user-profile.picture
- source:
  - host: firebase;
  - format: jpg, png;
  - aspect: any;

#### desk-profile.picture
- source:
  - host: firebase;
  - format: jpg, png;
  - aspect: any;

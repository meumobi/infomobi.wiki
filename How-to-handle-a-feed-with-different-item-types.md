## Problem
Our feed [items.latest](http://meumobi.com/docs/api#toc_35) return different type of items,
article and polls, each one has different fields and purposes. Our goal is render a list, when according with item type we show different fields and offer different behaviors.
Articles must show title and thumb. Polls has two versions, both have title and thumb, but ff the user not voted, it will be show the options to vote. Otherwise if he already voted, we will render the results. This behavior must be shareable to use on items-list and polls-details too.
### [articles](http://meumobi.com/docs/api#toc_14)
```ts
export interface Post {
  _id: string,
  author: string,
  description: string,
  images?: Array<any>,
  link: string,
  medias: Array<any>,
  parent_id: number,
  pubdate?: number,
  thumbnails?: Array<any>,
  title: string,
  type: string,
  created: number,
  format?: string,
  groups: Array<any>,
  guid: string,
  is_published?: boolean,
  modified: number,
  notification_id: string,
  order: number,
  published: number,
  site_id: number
}
```
### [polls](http://meumobi.com/docs/api#toc_33)
```ts
export interface Polls {
  _id: string,
  medias: Array<any>,
  parent_id: number,
  images?: Array<any>,
  thumbnails?: Array<any>,
  title: string,
  type: string,
  created: number,
  groups: Array<any>,
  guid: string,
  is_published?: boolean,
  modified: number,
  order: number,
  published: number,
  site_id: number,
  end_date: number,
  multiple_choices: boolean,
  options: Array<string>,
  results: Array<Vote>
}

interface Vote {
  user_id: string,
  values: Object,
  timestamp: number
}
```
### events
TBD

## Solution
Angular can render components dynamically through [ComponentFactoryResolver](https://angular.io/guide/dynamic-component-loader)  
So according with item type we choose the correct component. 
On items-headline we will render the correct component according with item.type. 

### File Structure
- components
  - items
    - items-headline
      - it receives a item and render the properly component according with item.type
    - articles-headline
      - it receive an article and render only the headline (title, thumb)
      - it can call articles details page 
    - polls-headline
      - component who shows title and thumb
      - if user voted == true it shows results
      - if user voted == false it shows options and allow user to vote
      - it is a smart component because it directly call items.service to send votes
    - **items (list)**
      - while items array is empty it renders skeleton items
      - when array is fulfilled it perform a loop for each item render a item-headline
- models
  - items-types
    - [articles](https://github.com/meumobi/ion-employee/wiki/How-to-handle-a-feed-with-different-item-types#articles)
    - [polls](https://github.com/meumobi/ion-employee/wiki/How-to-handle-a-feed-with-different-item-types#polls)
- pages
  - items-list
    - call items.service and pass items array to items component
  - articles-details
    - call items.service fetching articleById and use this data to render: title, media, description, author
    - call comments.service and fetch article comments to pass to comments component
  - polls-details
    - call items.service fetching postById and pass the return to polls component
    - call comments.service and fetch polls comments to pass to comments component
- providers
  - items
    - items.service
      - fetch items from api.service it returns an array of Items
      - send polls votes to api.service it must to notify changes

### ComponentFactoryResolver Example
html
```html
<ng-template #target></ng-template>
```
itemsheadline.ts
```ts
import { ComponentFactoryResolver } from '@angular/core';
import * as types from '../types/.';
export class ItemsHeadlineComponent {
  @Input('item') item;
  @ViewChild('target', { read: ViewContainerRef }) entry: ViewContainerRef;
  constructor(
    private componentFactoryResolver: ComponentFactoryResolver
  ) {
  ngOnInit() {
    this.loadComponent();
  }

  loadComponent() {
    this.entry.clear();
    //our dyn components names follow this rule: Name + Component. i.e. AnniversariesComponent, PollsComponent. 
    const className = this.item.type.charAt(0).toUpperCase() + this.item.type.substr(1) + 'Component';
    const componentFactory = this.componentFactoryResolver.resolveComponentFactory(types[className]);
    this.componentRef = this.entry.createComponent(componentFactory, this.entry.length, null, []);
    (this.componentRef.instance).data = this.item;
  }
}

```

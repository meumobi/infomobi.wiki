## Problem
Our feed [items.latest](http://meumobi.com/docs/api#toc_35) return different type of items,
article and polls, each one has different fields and purposes. Our goal is render a list, when according with item type we show different fields and offer different behaviors.

```ts
export interface Item {  
  _id: string,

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

export interface Articles extends Item {
  author: string,
  description: string,
}

export interface Polls extends Item {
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

## Solution
Angular can render components dynamically through [ComponentFactoryResolver](https://angular.io/guide/dynamic-component-loader)  
So according with item type we choose the correct component. 
On item-headline we will render the correct component according with item.type. 

### File Structure
- components
  - items
    - item-headline
      - it receives a item and render the properly component according with item.type
    - types
      - articles
        - it receive an article and render only the headline (title, thumb)
        - it can call articles details page 
      - polls
        - component who shows title and thumb
        - if user voted == true it shows results
        - if user voted == false it shows options and allow user to vote
        - it is a smart component because it directly call items.service to send votes
    - **items-list**
      - while items array is empty it renders skeleton items
      - when array is fulfilled it perform a loop for each item render a item-headline
- models
  - itemstypes
    - [articles](https://github.com/meumobi/ion-employee/wiki/How-to-handle-a-feed-with-different-item-types#articles)
    - [polls](https://github.com/meumobi/ion-employee/wiki/How-to-handle-a-feed-with-different-item-types#polls)
- pages
  - items
    - call items.service and pass items array to items-list component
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
item-headline.ts
```ts
import { ComponentFactoryResolver, ViewChild, ViewContainerRef, OnInit, OnDestroy } from '@angular/core';
import { Component, Input } from '@angular/core';
import * as types from '../types';

@Component({
  selector: 'item-headline',
  templateUrl: 'item-headline.html'
})
export class ItemHeadlineComponent implements OnInit, OnDestroy {
  @Input ('item') item; 
  @ViewChild('target', { read: ViewContainerRef }) entry: ViewContainerRef;
  componentRef: any;
  text: string;

  constructor(
    private componentFactoryResolver: ComponentFactoryResolver
  ) {}
  ngOnInit() {
    console.log(this.item);
    this.loadComponent();
  }
  ngOnDestroy() {
    this.componentRef.destroy(); 
  }

  getComponentName(name: string) {
    return name.charAt(0).toUpperCase() + name.substr(1) + 'Component';
  }

  loadComponent() {
    this.entry.clear();
    const className = this.getComponentName(this.item.type);
    const componentFactory = this.componentFactoryResolver.resolveComponentFactory(types[className]);
    this.componentRef = this.entry.createComponent(componentFactory, this.entry.length, null);
    (this.componentRef.instance).item = this.item;
  }
}

```

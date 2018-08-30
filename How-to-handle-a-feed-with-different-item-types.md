## Problem
Our feed [items.latest](http://meumobi.com/docs/api#toc_35) return different type of items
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
Angular can render components dynamically. 
So according with item type we choose the correct component. 

### File Structure
- components
  - items
    - articles-headline
      - fields: title, image
      - actions: open article-details 
    - polls-headline
      - fields: title, image, options/results
      - actions: vote on options
    - items (list)
      - render skeleton while items were not load
      - dynamic render polls/articles headlines
- models
  - items-types
    - articles
    - polls
- pages
  - items-list
    - interact with items.service
    - items - component
  - articles-details
    - title, media, description, author
    - comments - component
- providers
  - items
    - items.service
      - fetch items from api.service
      - send polls votes to api.service
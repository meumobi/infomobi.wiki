## feed
feed=items.latest return different type of items
### articles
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
### polls
```ts
export interface Polls {
  _id: string,
  medias: Array<any>,
  parent_id: number,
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

##
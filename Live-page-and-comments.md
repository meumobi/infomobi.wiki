# Comment layout

## Picture

## Title

## Body

# Comment model

```
export interface Comment {  
    _id: string,
    type: string
    data: object, // params for body inner components
    created: number,
    published: number,
    modified: number,
    isPublished: boolean
    site_id: number
}
```

## Picture
Could be clickable if user.picture (live-comment or post-comment for example), and lead to user profile.

## Title

Except if title equals user.displayName, need to be translated.

## Data
Is an Object who keeps the specific information about the comments. On Anniversaries for example, it contains a list of contacts.

## Type
Setting the comment type, ex.: {'anniversaries', 'live-comment', 'post-comment','ranking'}

Each type uses a different component, so according with the field value we render the correctly component. Ex: type=Message => MessageComponent, type=Anniversaries => AnniversariesComponent.

# Comment types

## live-comment

```
 data = {
  author: { // OR userProfile ???
    picture: string
    displayName: string,
    id: string
  }
  description: string,
  link?: string // ex.: "https://globoesporte.globo.com/futebol/copa-do-mundo/jogo/11-07-2018/croacia-inglaterra.ghtml"
  media: [
    {
      url: string
    }
  ]
}
```

### Url shortner & tracking open link

Could add params to track open link utm_source, utm_medium, utm_campaign.

## post-comment

```
post-comment
- data = {
  author: { // OR userProfile ???
    picture: string
    displayName: string,
    id: string
  }
  description: string,
  postDetails: {
    title: string,
    id: string
  }
  media: [
    {
      url: string
    }
  ]
}
```

## anniversaries

```
 data = {
  picture: string,
  title: string,
  users: [
    {
      picture: string,
      displayName: string,
      id: string
    }
  ],
  [] // OR array of userProfiles ???
  }
```

## ranking

## event

# Adding new comment type

Define data for each comment types

/!\ use camelCase for firebase fields name and snake_case for meumobi fields name

# Comment controls
Any comment could be deleted by user.admin or its author

# Comment models

On `./src/models/comment-types/` folder add one file per type (`anniversaries.ts`, `post-comment.ts`, etc.)
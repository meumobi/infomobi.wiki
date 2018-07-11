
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
=>    hidden/show ???
    site_id: number
}
```

## Picture
Could be clickable if use.picture, and should lead to user profile.

## Title

Except if title equals user.displayName, need to be translated.

## Body

## Data
is an Object who keeps the specific information about the comments. On Anniversaries, it contains a list of contacts.

## Type
setting the comment type, {'anniversaries', 'live-comment', 'post-comment','ranking'}

Each type use a different component, so according with the field value we render the correctly component. Ex: type=Message => MessageComponent, type=Anniversaries => AnniversariesComponent.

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

/!\ use camel case for firebase fields name and snake case for meumobi fields name
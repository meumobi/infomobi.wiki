The solution manage 2 types of profile {user, desk}

## User profile
Use profiles are automatically created on first login. They are filled by
- **mandatory fields**, extracted from auth data
  - firstName, lastName, email, domain
- **extra fields**, predefined fields editable by user on its account page
  - picture, displayName (pre-filled with concat of firstName and lastName), title, birthdate
- **optional fields**, 
  - landlinePhone, mobilePhone, skype, other (edit label/value)

## Desk profile
- **mandatory fields**
  - displayName, domain
- **extra fields**, predefined fields editable by user on its account page
  - picture, title
- **optional fields**, 
  - email, landlinePhone, mobilePhone, skype, address, other (edit label/value)

## Search term
the search is applied on fields displayName and title.
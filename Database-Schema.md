
![image](https://user-images.githubusercontent.com/99220434/179659918-f0c0a45c-4701-42c0-832e-f95bdb332a51.png)


# Four main criteria and Users

## `Users`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userName       | string(20)    | not null, unique
email          | string(100)   | not null, unique
hashedPassword | string(100)   | not null
createdAt      | timestamp     | not null
updatedAt      | timestamp     | not null

## `Board Relationships`  _Join table for Workspaces and Users_
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null, FK Users
cardId         | integer       | not null, FK Cards

## `Workspaces`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null, FK Users
name           | string(50)    | not null

## `Stacks`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null, FK Users
boardId        | integer       | not null, FK Boards
name           | string(50)    | not null
position       | integer       | not null, default 1

## `Boards`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null, FK Users
workspaceId    | integer       | not null, FK Workspaces
name           | string(50)    | not null
color          | string(100)   |

## `Cards`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null, FK Users
boardId        | integer       | not null, FK Boards
name           | string(50)    | not null
description    | Text          | not null
color          | string(100)   |
position       | integer       | not null, default 1

![image](https://user-images.githubusercontent.com/99220434/179657666-b4e1fa0c-9ab0-402e-9ec5-f99a2d0c8450.png)

## `Comments` _Bonus #1_
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null, FK Users
cardId         | integer       | not null, FK Cards
comment        | Text          | not null
createdAt      | timestamp     | not null
updatedAt      | timestamp     | not null

## `Checklists` _Bonus #2_
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null, FK Users
cardId         | integer       | not null, FK Cards
name           | string(50)    | not null
createdAt      | timestamp     | not null
updatedAt      | timestamp     | not null

## `Checklist Items` _Bonus #2_
Column Name   | Data Type     | Details
------------- | ------------- | -------------
id            | integer       | not null, primary key
checklistId   | integer       | not null, FK Checklists
checked       | Boolean       | not null, default False
name          | string(50)    | not null


## `Relationships Table`

| Model              | Has Many                                                                    | Belongs to Many   | Belongs to One    |
| ------------------ | --------------------------------------------------------------------------- | ----------------- | ----------------- |
| Users              | BoardRelationships, Workspaces, Comments, Boards, Stacks, Cards, Checklists | N/A               | N/A               |
| BoardRelationships | N/A                                                                         | Users, Workspaces | N/A               |
| Workspaces         | BoardRelationships, Boards                                                  | N/A               | Users             |
| Boards             | Stacks                                                                      | N/A               | Workspaces, Users |
| Stacks             | Cards                                                                       | N/A               | Boards, Users     |
| Cards              | Comments, Checklists                                                        | N/A               | Users, Stacks     |
| Comments           | N/A                                                                         | N/A               | Cards, Users      |
| Checklists         | ChecklistItems                                                              | N/A               | Cards, Users      |
| ChecklistItems     | N/A                                                                         | N/A               | Checklists        |

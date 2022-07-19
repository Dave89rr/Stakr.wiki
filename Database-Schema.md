![image](https://user-images.githubusercontent.com/99220434/179657666-b4e1fa0c-9ab0-402e-9ec5-f99a2d0c8450.png)

## `Users`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userName       | string(20)    | not null, unique
email          | string(100)   | not null, unique
hashedPassword | string(100)   | not null
createdAt      | timestamp     | not null
updatedAt      | timestamp     | not null

## `Comments`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null
cardId         | integer       | not null
cardId         | Text          | not null
createdAt      | timestamp     | not null
updatedAt      | timestamp     | not null

## `Checklists`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null
cardId         | integer       | not null
name           | string(50)    | not null
createdAt      | timestamp     | not null
updatedAt      | timestamp     | not null

## `Board Relationships`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null
cardId         | integer       | not null

## `Workspaces`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
ownerId        | integer       | not null
name           | string(50)    | not null

## `Boards`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
ownerId        | integer       | not null
workspaceId    | integer       | not null
name           | string(50)    | not null
color          | string(100)   |

## `Stacks`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null
boardId        | integer       | not null
name           | string(50)    | not null

## `Stacks`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userId         | integer       | not null
boardId        | integer       | not null
name           | string(50)    | not null
description    | Text          | not null
color          | string(100)   |

## `Checklist Items`
Column Name   | Data Type     | Details
------------- | ------------- | -------------
id            | integer       | not null, primary key
checklistId   | integer       | not null
checked       | Boolean       | not null
name          | string(50)    | not null
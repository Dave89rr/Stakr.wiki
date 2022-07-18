![image](https://user-images.githubusercontent.com/99220434/179624627-d97dc41d-5ffd-4886-8153-840b37714ffc.png)

## `Users`
Column Name    | Data Type     | Details
-------------  | ------------- | -------------
id             | integer       | not null, primary key
userName       | string(20)    | not null, unique
email          | string(100)   | not null, unique
hashedPassword | string(100)   | not null
createdAt      | timestamp     | not null
updatedAt      | timestamp     | not null
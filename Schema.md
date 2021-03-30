![ProductHuntSchema](https://user-images.githubusercontent.com/69159732/113058634-04575c00-9174-11eb-9da9-4304efded346.png)

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| fullName       | varchar   | not null              |
| picture        | url       |                       |
| email          | email     | unique, not null      |
| biography      | text      |                       |
| hashedPassword | varchar   | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* Sequelize `belongsToMany` `Products` through `ProductMakers` association 
* Sequelize `belongsToMany` `Products` through `ProductLikes` association  
* Sequelize `hasMany` `Comments` association 
* Sequelize `belongsToMany` `Comments` through `CommentLikes` association


## Products

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| productName | varchar   | not null              |
| description | text      |                       |
| defaultImg  | url       | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* Sequelize `belongsToMany` `Users` through `ProductMakers` association 
* Sequelize `hasMany` `Comments` association  
* Sequelize `belongsToMany` `Users` through `ProductLikes` association
* Sequelize `hasMany` `ProductPhotos` 

## ProductPhotos

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| productId      | integer   | not null              |
| productPicture | url       |                       |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* `productId` references `Products` table
* Sequelize `belongsTo` `Products` association 

## ProductMakers

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `productId` references `Products` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Products` association 
* Sequelize `belongsTo` `Users` association 

## Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| comment     | varchar   | not null              |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `productId` references `Products` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Products` association 
* Sequelize `belongsTo` `Users` association 
* Sequelize `belongsToMany` `Users` through `CommentLikes` association 

## CommentLikes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| commentId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `commentId` references `Comments` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Comments` association 
* Sequelize `belongsTo` `Users` association 

## ProductLikes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `productId` references `Products` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Products` association 
* Sequelize `belongsTo` `Users` association 

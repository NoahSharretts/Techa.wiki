![](https://i.imgur.com/LnuryL9.png)

## `Users`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null              |
| email          | email     | not null, unique      |
| hashedPassword | password  | not null              |
| photo          | string    | not null              |

##  `Friends`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| followingId | integer   | not null, foreign key |   

* `userId` references `Users` table
* `followingId` references `Users` table          

## `Likes`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | not null              |
| postId         | integer   | not null, foreign key |

* `userId` references `Users` table
* `postId` references `Posts` table

## `Posts`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | not null, foreign key |
| topicId        | integer   | not null, foreign key |
| body           | text      | not null              |
| photo          | string    | not null              |

* `userId` references `Users` table
* `topicId` references `Topics` table

## `Topics`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| name           | string    | not null              |

## `Comments`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | not null, foreign key |
| body           | text      | not null              |
| postId         | integer   | not null, foreign key |

* `userId` references `Users` table
* `postId` references `Posts` table

![image](./pictures/dbDiagram.png)

# Users

|  column name   | datatype  |        details        |
| :------------: | :-------: | :-------------------: |
|       id       |    int    | not null, primary key |
|    username    |  varchar  |   not null, unique    |
|     email      |  varchar  |   not null, unique    |
| hashedPassword | varbinary |       not null        |
|   createdAt    | timestamp |       not null        |
|   updatedAt    | timestamp |       not null        |

# Games

|  column name   | datatype  |        details        |
| :------------: | :-------: | :-------------------: |
|       id       |    int    | not null, primary key |
|    ownerId     |    int    |       not null        |
|     title      |  varchar  |   not null, unique    |
|  description   |   text    |       not null        |
|      url       |  varchar  |                       |
|    steamUrl    |  varchar  |                       |
|  releaseDate   | timestamp |                       |
| currentVersion |  varchar  |                       |
|   createdAt    | timestamp |       not null        |
|   updatedAt    | timestamp |       not null        |

* `ownerId` references `Users.id`

# Reviews

| column name | datatype  |        details        |
| :---------: | :-------: | :-------------------: |
|     id      |    int    | not null, primary key |
|   userId    |    int    |       not null        |
|   gameId    |    int    |       not null        |
|    body     |   text    |       not null        |
|   rating    |    int    |       not null        |
|  createdAt  | timestamp |       not null        |
|  updatedAt  | timestamp |       not null        |

* `userId` references `Users.id`
* `gameId` references `Games.id`
# DataBase

* We are using PostgresQL for the relation
* We are using docker for localhosting (details about online hosting will be added later) https://youtu.be/FDBGsS3UVjw
* We are using prisma and the prisma Client for the TypeORM https://www.prisma.io/docs/concepts/overview/what-is-prisma

# DataBase Schema

![Entity Relationship Diagram1](https://user-images.githubusercontent.com/78546122/169606907-48d6692c-c3ac-4484-8bfe-550ccc573c62.jpg)

# Quick Run of the DataBase

1. Install Docker on your system
2. yarn add prisma //to add prisma
2. yarn add @prisma/client  //this is what you'll need to communicate with the database
3. docker compose up -d //to Start the DB
4. yarn prisma generate //to prepare the prisma schema
5. npx prisma studio -to view the database using prisma studios

# DataBase

* We are using PostgresQL for the relation
* We are using docker for localhosting (details about online hosting will be added later) https://youtu.be/FDBGsS3UVjw
* We are using prisma and the prisma Client for the TypeORM https://www.prisma.io/docs/concepts/overview/what-is-prisma

# DataBase Schema



# Quick Run of the DataBase

1. Install Docker on your system
2. yarn prisma add @prisma/client
3. docker compose up -d -Start the DB
4. yarn prisma generate -prepare the prisma schema
5. npx prisma studio -to view the database using prisma studios
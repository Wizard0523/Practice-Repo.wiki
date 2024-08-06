# ORM
What is an ORM?

Object Relational Mapper -- basically OOP for a database

# Prisma
Prisma is a database agnostic type safe **ORM**. 

It supports most databases

handles:
* schemas
* migrations
* seeding?
* sophisticated writes

# Setup:
![image](https://github.com/user-attachments/assets/c4bb4a04-86a6-49a1-9722-de7017119a37)

![image](https://github.com/user-attachments/assets/9b1d6d53-c75a-4498-8d99-221a4d1aa7d6)

![image](https://github.com/user-attachments/assets/529118e0-152f-4bf0-b1c2-ccfb5455823a)

![image](https://github.com/user-attachments/assets/3a88680b-a2d6-483f-882e-ff7ce718a57a) <br>
https://www.prisma.io/docs/getting-started

# Prisma Schemas
## Adding User model
Video tutorial: https://frontendmasters.com/courses/api-design-nodejs-v4/product-model/ <br>
Prisma Model Docs: https://www.prisma.io/docs/orm/prisma-schema/data-model/models 

![image](https://github.com/user-attachments/assets/58d1c7d1-8fef-4701-a5eb-39fa85f89feb) <br>
Lets break it down:
* model User {} -- A model is like the blueprint for a table in the DB. The table is named User, and has fields for id, createdAt, username and password.
* id String @id @default(uuid()) -- id is the name of the field, String is the type, @id is an attribute: https://www.prisma.io/docs/orm/prisma-schema/data-model/models#defining-attributes and it is like a key to the table?, @default(uuid()) sets the default value, and uuid() generates a random string. 

# Relationships
https://www.prisma.io/docs/orm/prisma-schema/data-model/relations

@relation()

# Migrations
https://frontendmasters.com/courses/api-design-nodejs-v4/migrations/



I'm getting this error: <br>
![image](https://github.com/user-attachments/assets/262d86c6-b9b7-4559-8222-b284de2d8b6e)

it looks like the migration was successful, but the Prisma client didn't get generated.

![image](https://github.com/user-attachments/assets/85c445fc-d520-4a3c-a203-93f64f5e5b3f) <br>
After trying these commands, I'm back to the same error.




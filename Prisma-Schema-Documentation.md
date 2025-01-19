### **Generators and Data Sources**

- **Generator (`generator client`)**: Uses `prisma-client-js` to generate a Prisma Client for interacting with the database.  
- **Data Source (`datasource db`)**: Connects to a PostgreSQL database using a connection URL provided in the `DATABASE_URL` environment variable.

### **Models**

#### **User**  
Represents the users of the application.  

| Field            | Type    | Attributes                            | Description                                   |  
|-------------------|---------|----------------------------------------|-----------------------------------------------|  
| userId           | Int     | `@id`, `@default(autoincrement())`    | Primary key, auto-incremented.               |  
| hashedPassword   | String  |                                        | The user's hashed password.                  |  
| mail             | String  | `@unique`                             | Unique email address of the user.            |  
| externalProvider | Boolean | `@default(false)`                     | Indicates if the user is using an external provider. |  
| tokens           | Token[] |                                        | Associated authentication tokens.            |  
| plums            | Plum[]  |                                        | Related Plum records.                        |  
| actions          | Action[]|                                        | Actions created by the user.                 |  
| triggers         | Trigger[]|                                       | Triggers associated with the user.           |  
---

#### **Token**  
Represents authentication tokens for users.  

| Field         | Type   | Attributes                         | Description                                |  
|---------------|--------|-------------------------------------|--------------------------------------------|  
| id            | Int    | `@id`, `@default(autoincrement())` | Primary key, auto-incremented.            |  
| user          | User   | `@relation(fields: [userId], references: [userId])` | Associated user.                        |  
| userId        | Int    |                                     | Foreign key to the User model.            |  
| provider      | String |                                     | Authentication provider (e.g., Google).   |  
| tokenHashed   | String |                                     | The hashed token value.                   |  
| scope         | Int    |                                     | Token scope (e.g., permissions).          |  
| creationDate  | String |                                     | The creation date of the token.           |  

---

#### **Plum**  
Represents actions and triggers linked together in a workflow.  

| Field       | Type     | Attributes                         | Description                                |  
|-------------|----------|-------------------------------------|--------------------------------------------|  
| id          | Int      | `@id`, `@default(autoincrement())` | Primary key, auto-incremented.            |  
| name        | String   |                                     | Name of the Plum.                         |  
| user        | User     | `@relation(fields: [userId], references: [userId])` | Associated user.                        |  
| userId      | Int      |                                     | Foreign key to the User model.            |  
| action      | Action   | `@relation(fields: [actionId], references: [id])` | Linked Action.                          |  
| actionId    | Int      |                                     | Foreign key to the Action model.          |  
| trigger     | Trigger  | `@relation(fields: [triggerId], references: [id])` | Linked Trigger.                         |  
| triggerId   | Int      |                                     | Foreign key to the Trigger model.         |  
| status      | Boolean  | `@default(true)`                   | Whether the Plum is active.               |  
| updatedAt   | DateTime | `@updatedAt`                       | Timestamp of the last update.             |  
---

#### **ActionTemplate**  
Defines templates for reusable actions.  

| Field         | Type      | Attributes                         | Description                              |  
|---------------|-----------|-------------------------------------|------------------------------------------|  
| id            | Int       | `@id`, `@default(autoincrement())` | Primary key, auto-incremented.          |  
| name          | String    |                                     | Name of the action template.            |  
| actFunc       | String    | `@unique`                          | Function associated with the action.    |  
| valueTemplate | Json      |                                     | JSON template for action values.        |  
| provider      | String    |                                     | Provider associated with the action.    |  
| actions       | Action[]  |                                     | Related actions.                        |  

---
#### **Action**  
Represents a specific action based on an `ActionTemplate`.  

| Field             | Type            | Attributes                         | Description                              |  
|--------------------|-----------------|-------------------------------------|------------------------------------------|  
| id                | Int             | `@id`, `@default(autoincrement())` | Primary key, auto-incremented.          |  
| actionValue       | Json            |                                     | JSON value of the action.               |  
| actionTemplate    | ActionTemplate  | `@relation(fields: [actionTemplateId], references: [id])` | Template for the action.             |  
| actionTemplateId  | Int             |                                     | Foreign key to the ActionTemplate.      |  
| plums             | Plum[]          |                                     | Associated Plum records.                |  
| user              | User            | `@relation(fields: [userId], references: [userId])` | Associated user.                     |  
| userId            | Int             |                                     | Foreign key to the User model.          |  

---
#### **TriggerTemplate**  
Defines templates for triggers.  

| Field         | Type     | Attributes                         | Description                              |  
|---------------|----------|-------------------------------------|------------------------------------------|  
| id            | Int      | `@id`, `@default(autoincrement())` | Primary key, auto-incremented.          |  
| name          | String   |                                     | Name of the trigger template.           |  
| provider      | String   |                                     | Associated provider.                    |  
| type          | String   |                                     | Type of the trigger.                    |  
| trigFunc      | String   | `@unique`                          | Function invoked by the trigger.        |  
| valueTemplate | Json     |                                     | JSON template for trigger values.       |  
| triggers      | Trigger[]|                                     | Related Trigger records.                |  

---
#### **Trigger**  
Represents a specific trigger based on a `TriggerTemplate`.  

| Field             | Type            | Attributes                         | Description                              |  
|--------------------|-----------------|-------------------------------------|------------------------------------------|  
| id                | Int             | `@id`, `@default(autoincrement())` | Primary key, auto-incremented.          |  
| triggerValue      | Json            |                                     | JSON value of the trigger.              |  
| triggerTemplate   | TriggerTemplate | `@relation(fields: [triggerTemplateId], references: [id])` | Template for the trigger.            |  
| triggerTemplateId | Int             |                                     | Foreign key to the TriggerTemplate.      |  
| plums             | Plum[]          |                                     | Associated Plum records.                |  
| user              | User            | `@relation(fields: [userId], references: [userId])` | Associated user.                     |  
| userId            | Int             |                                     | Foreign key to the User model.          |  

---
### **Relations Overview**  
- **User ↔ Token**: One user can have multiple tokens.  
- **User ↔ Plum**: One user can have multiple Plum records.  
- **Plum ↔ Action & Trigger**: Each Plum links an Action to a Trigger.  
- **Action ↔ ActionTemplate**: Each Action is based on an ActionTemplate.  
- **Trigger ↔ TriggerTemplate**: Each Trigger is based on a TriggerTemplate.  


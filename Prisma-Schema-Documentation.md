<h3><strong>Generators and Data Sources</strong></h3>
<ul>
<li><strong>Generator (<code>generator client</code>)</strong>:Uses <code>prisma-client-js</code> to generate a Prisma Client for interacting with the database.</li>
<li><strong>Data Source (<code>datasource db</code>)</strong>:Connects to a PostgreSQL database using a connection URL provided in the <code>DATABASE_URL</code> environment variable.</li>
</ul>
<hr>
<h3><strong>Models</strong></h3>
<h3><strong>User</strong></h3>
<p>Represents the users of the application.</p>

Field | Type | Attributes | Description
-- | -- | -- | --
userId | Int | @id, @default(autoincrement()) | Primary key, auto-incremented.
username | String |   | The user's name.
hashedPassword | String |   | The user's hashed password.
mail | String | @unique | Unique email address of the user.
tokens | Token[] |   | Associated authentication tokens.
plums | Plum[] |   | Related Plum records.


<hr>
<h3><strong>Token</strong></h3>
<p>Represents authentication tokens for users.</p>

Field | Type | Attributes | Description
-- | -- | -- | --
id | Int | @id, @default(autoincrement()) | Primary key, auto-incremented.
user | User | @relation(fields: [userId], references: [userId]) | Associated user.
userId | Int |   | Foreign key to the User model.
provider | String |   | Authentication provider (e.g., Google).
tokenHashed | String |   | The hashed token value.
scope | Int |   | Token scope (e.g., permissions).
creationDate | String |   | The creation date of the token.


<hr>
<h3><strong>Plum</strong></h3>
<p>Represents actions and triggers associated with users.</p>

Field | Type | Attributes | Description
-- | -- | -- | --
id | Int | @id, @default(autoincrement()) | Primary key, auto-incremented.
user | User | @relation(fields: [userId], references: [userId]) | Associated user.
userId | Int |   | Foreign key to the User model.
action | Action | @relation(fields: [actionId], references: [id]) | Linked Action.
actionId | Int |   | Foreign key to the Action model.
trigger | Trigger | @relation(fields: [triggerId], references: [id]) | Linked Trigger.
triggerId | Int |   | Foreign key to the Trigger model.


<hr>

<h3><strong>ActionTemplate</strong></h3>
<p>Defines templates for actions, including logic and value structures.</p>

Field | Type | Attributes | Description
-- | -- | -- | --
id | Int | @id, @default(autoincrement()) | Primary key, auto-incremented.
name | String |   | The name of the action template.
actFunc | String |   | The function associated with the action.
valueTemplate | Json |   | JSON template for action values.
actions | Action[] |   | Related Action records.


<hr>

<h3><strong>Action</strong></h3>
<p>Represents a specific action based on an <code>ActionTemplate</code>.</p>

Field | Type | Attributes | Description
-- | -- | -- | --
id | Int | @id, @default(autoincrement()) | Primary key, auto-incremented.
actionValue | Json |   | JSON value of the action.
actionTemplate | ActionTemplate | @relation(fields: [actionTemplateId], references: [id]) | Template for the action.
actionTemplateId | Int |   | Foreign key to the ActionTemplate.
plums | Plum[] |   | Associated Plum records.


<hr>

<h3><strong>TriggerTemplate</strong></h3>
<p>Defines templates for triggers, including provider and logic.</p>

Field | Type | Attributes | Description
-- | -- | -- | --
id | Int | @id, @default(autoincrement()) | Primary key, auto-incremented.
name | String |   | The name of the trigger template.
provider | String |   | Trigger's associated provider.
type | String |   | Type of the trigger.
trigFunc | String |   | The function invoked by the trigger.
valueTemplate | Json |   | JSON template for trigger values.
triggers | Trigger[] |   | Related Trigger records.


<hr>

<h3><strong>Trigger</strong></h3>
<p>Represents a specific trigger based on a <code>TriggerTemplate</code>.</p>

Field | Type | Attributes | Description
-- | -- | -- | --
id | Int | @id, @default(autoincrement()) | Primary key, auto-incremented.
triggerValue | Json |   | JSON value of the trigger.
triggerTemplate | TriggerTemplate | @relation(fields: [triggerTemplateId], references: [id]) | Template for the trigger.
triggerTemplateId | Int |   | Foreign key to the TriggerTemplate.
plums | Plum[] |   | Associated Plum records.


<hr>

### **Relations Overview**

- **User ↔ Token**: One user can have multiple tokens.
- **User ↔ Plum**: One user can have multiple `Plum` records.
- **Plum ↔ Action & Trigger**: Each `Plum` links an `Action` to a `Trigger`.
- **Action ↔ ActionTemplate**: Each `Action` is based on an `ActionTemplate`.
- **Trigger ↔ TriggerTemplate**: Each `Trigger` is based on a `TriggerTemplate`.

---

This schema structures users, authentication, actions, and triggers in a relational database, providing flexibility for building dynamic workflows and integrations.
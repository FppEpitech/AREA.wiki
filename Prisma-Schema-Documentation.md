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
<!-- notionvc: 4df4e81c-4876-44ec-bc30-d0c7a5a8e4d6 -->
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


<!-- notionvc: 74b4b284-cccc-4968-b875-9e529bae04f7 -->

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
<!-- notionvc: 400d97aa-8634-4ea7-b794-523afaa7ee9c -->
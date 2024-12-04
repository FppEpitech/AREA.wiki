<h1>Prisma Schema Documentation</h1>
<h3><strong>Generators and Data Sources</strong></h3>
<ul>
<li><strong>Generator (<code>generator client</code>)</strong>:Uses <code>prisma-client-js</code> to generate a Prisma Client for interacting with the database.</li>
<li><strong>Data Source (<code>datasource db</code>)</strong>:Connects to a PostgreSQL database using a connection URL provided in the <code>DATABASE_URL</code> environment variable.</li>
</ul>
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
<h3><strong>Relations Overview</strong></h3>
<ul>
<li><strong>User ↔ Token</strong>: One user can have multiple tokens.</li>
<li><strong>User ↔ Plum</strong>: One user can have multiple <code>Plum</code> records.</li>
<li><strong>Plum ↔ Action &amp; Trigger</strong>: Each <code>Plum</code> links an <code>Action</code> to a <code>Trigger</code>.</li>
<li><strong>Action ↔ ActionTemplate</strong>: Each <code>Action</code> is based on an <code>ActionTemplate</code>.</li>
<li><strong>Trigger ↔ TriggerTemplate</strong>: Each <code>Trigger</code> is based on a <code>TriggerTemplate</code>.</li>
</ul>
<hr>
<p>This schema structures users, authentication, actions, and triggers in a relational database, providing flexibility for building dynamic workflows and integrations.</p>
<!-- notionvc: d31ece1a-3f94-4093-ac78-45a739a9681b -->
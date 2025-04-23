<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>You can structure a <strong>PostgreSQL</strong> database table to store calendar event bookings with relevant details. Here's an example schema:</p>
<h3><strong>Table: event_bookings</strong></h3>

Column Name | Data Type | Description
-- | -- | --
id | SERIAL PRIMARY KEY | Unique identifier for each event
project_name | VARCHAR(255) | Name of the associated project
start_date | TIMESTAMP | Event start date and time
end_date | TIMESTAMP | Event end date and time
note | TEXT | Additional details about the event


<h3><strong>Example Query to Create Table</strong></h3>
<pre><code class="language-sql">CREATE TABLE event_bookings (
    id SERIAL PRIMARY KEY,
    project_name VARCHAR(255) NOT NULL,
    start_date TIMESTAMP NOT NULL,
    end_date TIMESTAMP NOT NULL,
    note TEXT
);
</code></pre>
<p>Would you like help with queries to insert, update, or retrieve data from this structure? 🚀</p>
<!--EndFragment --></BODY></HTML>

<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>You can create a <strong>projects</strong> table to store static project data and establish a relationship with the <code>event_bookings</code> table using a <strong>foreign key</strong>. Here's how you can structure it in PostgreSQL:</p>
<h3><strong>Table: projects</strong></h3>

Column Name | Data Type | Description
-- | -- | --
id | SERIAL PRIMARY KEY | Unique identifier for each project
name | VARCHAR(255) NOT NULL | Name of the project
description | TEXT | Details about the project


<h3><strong>Modify event_bookings to Link Projects</strong></h3>
<p>You'll want to <strong>replace</strong> <code>project_name</code> with a foreign key that references the <code>projects</code> table:</p>
<pre><code class="language-sql">CREATE TABLE projects (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT
);

CREATE TABLE event_bookings (
    id SERIAL PRIMARY KEY,
    project_id INT NOT NULL,
    start_date TIMESTAMP NOT NULL,
    end_date TIMESTAMP NOT NULL,
    note TEXT,
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE
);
</code></pre>
<p>Now, each event booking is linked to a project by <code>project_id</code>. Would you like help with inserting data or retrieving it efficiently? 🚀</p>
<!--EndFragment --></BODY></HTML>
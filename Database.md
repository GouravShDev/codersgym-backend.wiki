<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Users Table Schema Documentation</h1>
<h2>Table: <code inline="">users</code></h2>
<p>This table stores user-related information, including authentication details, profile information, and friends list.</p>
<h3><strong>Schema</strong></h3>
<pre><code class="language-sql">CREATE TABLE users (
    username VARCHAR(50) PRIMARY KEY,
    email VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    bio TEXT DEFAULT NULL,
    profile_picture VARCHAR(255) DEFAULT NULL,
    selected_platform VARCHAR(50) DEFAULT NULL,
    friends VARCHAR(50)[] DEFAULT '{}', -- Store friends as usernames
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
</code></pre>
<h2><strong>Column Descriptions</strong></h2>

Column | Type | Constraints | Description
-- | -- | -- | --
username | VARCHAR(50) | PRIMARY KEY | Unique identifier for each user.
email | VARCHAR(100) | NOT NULL UNIQUE | Unique email address for authentication.
password | VARCHAR(255) | NOT NULL | Hashed password for security.
first_name | VARCHAR(50) | NOT NULL | User's first name.
last_name | VARCHAR(50) | NOT NULL | User's last name.
bio | TEXT | DEFAULT NULL | Short bio or description.
profile_picture | VARCHAR(255) | DEFAULT NULL | URL to the user's profile picture.
selected_platform | VARCHAR(50) | DEFAULT NULL | User's preferred coding platform.
friends | VARCHAR(50)[] | DEFAULT '{}' | List of usernames representing user friends.
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Timestamp when the user was created.
updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | Timestamp when the user was last updated.


<h2><strong>Notes</strong></h2>
<ul>
<li><code inline="">username</code> is the <strong>primary key</strong>, ensuring uniqueness for each user.</li>
<li><code inline="">email</code> is <strong>unique</strong> to prevent duplicate registrations.</li>
<li><code inline="">password</code> should be <strong>hashed</strong> before storage for security.</li>
<li><code inline="">friends</code> is stored as an <strong>array of usernames</strong>, simplifying direct relationships.</li>
</ul>
<h2><strong>Queries</strong></h2>
<h3><strong>Insert a new user</strong></h3>
<pre><code class="language-sql">INSERT INTO users (username, email, password, first_name, last_name, bio, profile_picture)
VALUES ('coder123', 'coder@example.com', 'hashed_password', 'John', 'Doe', 'Passionate coder!', 'https://example.com/johndoe.jpg');
</code></pre>
<h3><strong>Retrieve a user's friends</strong></h3>
<pre><code class="language-sql">SELECT * FROM users WHERE username = ANY (
    SELECT unnest(friends) FROM users WHERE username = 'coder123'
);
</code></pre>
<h3><strong>Update user profile</strong></h3>
<pre><code class="language-sql">UPDATE users 
SET bio = 'Updated bio', profile_picture = 'https://example.com/newpic.jpg' 
WHERE username = 'coder123';
</code></pre>
<h3><strong>Delete a user</strong></h3>
<pre><code class="language-sql">DELETE FROM users WHERE username = 'coder123';
</code></pre>
<h2><strong>Future Enhancements</strong></h2>
<ul>
<li>Implement <strong>friend request system</strong> with pending/accepted status.</li>
<li>Add <strong>OAuth authentication</strong> for social login support.</li>
<li>Store <strong>user activity logs</strong> for better tracking.</li>
</ul>
<hr>
<!--EndFragment-->
</body>
</html>
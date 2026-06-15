# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**

--- `INNER JOIN` is joining two rows with matching data. `LEFT JOIN` returns aall rows from the left table even if there is no matching data in the right table. One example of using `INNER JOIN` is if I wanted to see all only the events that have  all at least one RSVP. One example of using `LEFT JOIN` is if I wanted to see all the events, and including events that no one has RSVP'D to yet.

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**

--- This query would return each user's username along with the total number of bookmarks they have created. `LEFT JOIN` is used here so every user appears in the results even if they do not have any matching bookmarks. `COUNT(bookmarks.bookmark_id)` function counts only the existing bookmark records, so users with no bookmarks will have a count of 0. 

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**

--- `pg` library is a Node.js package that allows JavScript applications to connect to PostgreSQL and run SQL queries. On its own JavaScript cannot communicate directly with PostgreSQL, so the `pg` is the library that holds the connection between the application and the database. This is a example of a connection pool that is a group of reuseable database connections that help to improve performance because not every query needs a whole new connection made every new query.

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

--- A parameterized query uses placeholders instead of inserting user input directly into a SQL statement. This adds more protection for the database from SQL injections attacks because the input is treated as data instead of as executable SQl. 

```js
pool.query("SELECT * FROM users WHERE username = $1",[username]);
```

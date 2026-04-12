# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**

--- 
- `INNER JOIN` only returns rows with a match in both tables while `LEFT JOIN` will return rows with a match and rows with no value. For example, with `INNER JOIN` it's like an invite to a party for couples only(under a certain condition, you're invited) while `LEFT JOIN` is an all is welcome party, whether you have a partner or not you are invited. Inner join removes the data that doesnt satisfy the clause and left join accepts the data but gives it a null value.

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**

---
- The query will return a count of all bookmarks made by the user and group them by the user id. The reason users with zero bookmarks still appear is because `LEFT JOIN` is a keyword that returns all rows even if they dont have a match with another table. 

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**

---

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

---

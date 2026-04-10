# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:** This **flat table** violates three rules of normalization. First, while `checkout_id` acts as a primary key for this table, the entities within it (patrons, books, and genres) have no dedicated primary keys, making it impossible to reference them in another table. Second, the `genres` column is not atomic; they are represented as a list separated by a comma (`"Fiction, Historical"`). Every value needs its own row. Third, columns like `book_title` and `patron_email` depend on `book_id` and `patron_id`, respectively. They shouldn't depend on the `checkout_id`.

To fix this, I would have five tables: `genres`, `books`, `patrons`, `checkouts`, and  `book_genres` association table. Each table will have a unique ID that will be referenced by other entities. `book_genres` will combine `book_id` and `genre_id` to represent a unique combination to represent a many-to-many relationship. `books` and `patrons` will be parent identities, and `checkouts` will reference the `patron_id` and `book_id` to uniquely identify each order. These changes will normalize our tables to adhere to all rules.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:** Consider a job board: a company can post many job listings, but each job listing belongs to only one company. This is considered a one-to-many relationship. In a relational database, the `job_listings` table will reference the `companies` table by holding a foreign key to the `company_id`. 

A many-to-many relationship exists between applications and job listings: an applicant can apply to many job listings, and a listing can receive applications from many applicants. This can't be represented with a single foreign key column on either table without violating atomicity. Instead, an association table will serve as a "bridge" that connects two or more tables that are not related to each other. For instance, you can have an `applications` association table that will reference an `applicant_id` and the `job_listing_id` as `UNIQUE(applicant_id, job_listing_id)`. This constraint prevents the same applicant from appearing on the same listing twice, while still allowing each applicant to apply to many listings and each listing to receive many applicants.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:** Referential integrity is the guarantee that a foreign key always points to a record that exists in the referenced entity. PostgreSQL enforces this behavior through the `REFERENCES` constraint. If an insert with an id that doesn't exist happens, PostgreSQL will reject it. Because of this rule, if you drop a table that's referenced by another, then you will get a **foreign constraint error** because the child table still references the rows that would no longer exist. Because of this, it's important to drop the most-dependent tables first, and create them last.

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:** An association table needs a `UNIQUE(col1, col2)` constraint because that prevents duplicate pairing, like a student being enrolled in the same class twice. Without it, nothing stops the database from inserting two records with identical foreign values, which would create inconsistent data in the relationship. If we were to assign a `UNIQUE` constraint to each individual column, then each student could only ever appear once in a row. This would mean that a student could only be in one class, and that a class could only have one student.

--

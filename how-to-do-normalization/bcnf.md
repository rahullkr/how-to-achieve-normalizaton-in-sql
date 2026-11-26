# Boyce-Codd Normal Form (BCNF)

BCNF is stricter than 3NF. A table is in BCNF when, for **every** functional
dependency `X -> Y`, `X` is a superkey (a candidate key, or a superset of one). In
plain words: a column may only be determined by the whole key. 3NF permits a
non-key column to be determined by another non-key column when the result is part
of a candidate key; BCNF removes that exception.

. Let's understand with an example
Consider a university database.

Rules:
1. A student can study multiple subjects.
2. Each subject has exactly one instructor.
3. Each instructor teaches exactly one subject.
Our table:

student_subject_instructor
student_id	subject	instructor
1	Java	Rahul
1	SQL	Amit
2	Java	Rahul
3	SQL	Amit
4	Python	Neha

Let's identify the functional dependencies.
\[
(student\_id, subject) \rightarrow instructor
\]

A student studying a particular subject has one instructor.
\[
instructor \rightarrow subject
\]

Each instructor teaches only one subject.

And because each subject has one instructor:
\[
subject \rightarrow instructor
\]

**Why these dependencies matter here:** the declared primary key
`(student_id, subject)` determines `instructor`, which is fine. But `instructor`
alone determines `subject`, and `subject` alone determines `instructor`. Neither
`instructor` nor `subject` identifies a whole row on its own (Rahul teaches student
1 and student 2; Java is taken by student 1 and student 2), so neither is a
superkey. Those two dependencies are exactly what break BCNF.

3. Identify the candidate keys
We have two candidate keys:
1. (student_id, subject)
2. (student_id, instructor)
Why?
- Student + subject uniquely identifies the instructor.
- Student + instructor uniquely identifies the subject because each instructor teaches one subject.
Both combinations identify every row.

**BCNF test:** a determinant must be a superkey. `(student_id, subject)` and
`(student_id, instructor)` are candidate keys, so they pass. But in
`instructor -> subject` the determinant is only `instructor`, and in
`subject -> instructor` it is only `subject`; neither identifies a whole row.
Because `subject` and `instructor` are part of candidate keys, 3NF allows these
dependencies — BCNF does not. That is the difference between the two normal forms.

But look at this dependency:
\[
instructor \rightarrow subject
\]

Is instructor alone a candidate key?

No! Rahul can teach Java to multiple students.

Therefore, instructor cannot uniquely identify an entire row.

That also explains the redundancy: the pair `(Java, Rahul)` is stored once for
student 1 and again for student 2, and `(SQL, Amit)` is stored for students 1 and 3.
If Rahul changes subject, several rows must change, and a new instructor/subject
pair cannot be recorded until a student is assigned.

Step 1: Create the original table
CREATE TABLE student_subject_instructor (
    student_id INT,
    subject VARCHAR(50),
    instructor VARCHAR(50),

    PRIMARY KEY (student_id, subject)
);


Insert sample data:
INSERT INTO student_subject_instructor
VALUES
(1, 'Java', 'Rahul'),
(1, 'SQL', 'Amit'),
(2, 'Java', 'Rahul'),
(3, 'SQL', 'Amit'),
(4, 'Python', 'Neha');

### Step 1 — `student_subject_instructor` (the original table)

- **Command:** creates the teaching table with `student_id`, `subject`,
  `instructor` and a composite primary key `(student_id, subject)`, then inserts the
  five sample rows.
- **Why:** it reproduces the problem in a concrete table so the fix is visible.
- **Change:** `(Java, Rahul)` appears in the rows for students 1 and 2, and
  `(SQL, Amit)` appears for students 1 and 3.
- **Result:** the table is in 1NF, 2NF and 3NF, but **not BCNF**, because
  `instructor -> subject` and `subject -> instructor` have determinants that are
  not superkeys.


Step 2: Create instructor_subject
CREATE TABLE instructor_subject (
    instructor VARCHAR(50) PRIMARY KEY,
    subject VARCHAR(50) UNIQUE
);

INSERT INTO instructor_subject
SELECT DISTINCT instructor, subject
FROM student_subject_instructor;

### Step 2 — `instructor_subject`

- **Command:** creates a table with `instructor` as primary key and `subject` as
  `UNIQUE`, then fills it with the distinct instructor/subject pairs from the
  original table.
- **Why:** this table isolates the two dependencies that broke BCNF. The primary
  key enforces `instructor -> subject`; `UNIQUE` on `subject` enforces
  `subject -> instructor` and makes `subject` a candidate key. Both determinants
  are now superkeys.
- **Change:** five source rows collapse to three:
  `(Rahul, Java)`, `(Amit, SQL)`, `(Neha, Python)`. `DISTINCT` removes the repeated
  pairs.
- **Result:** the instructor/subject relationship is stored once, and the table is
  in BCNF.


Step 3: Create student_instructor
CREATE TABLE student_instructor (
    student_id INT,
    instructor VARCHAR(50),

    PRIMARY KEY (student_id, instructor),

    FOREIGN KEY (instructor)
        REFERENCES instructor_subject(instructor)
);

INSERT INTO student_instructor
SELECT DISTINCT student_id, instructor
FROM student_subject_instructor;

### Step 3 — `student_instructor`

- **Command:** creates a table with composite primary key `(student_id,
  instructor)` and a foreign key from `instructor` to
  `instructor_subject(instructor)`, then inserts the distinct student/instructor
  pairs from the original table.
- **Why:** once `instructor_subject` exists, `subject` can be looked up from
  `instructor`, so this table only needs to record which instructor each student
  has. The composite key is needed because one student can have several
  instructors. The foreign key prevents an instructor that does not exist in the
  lookup table.
- **Change:** five rows — `(1, Rahul)`, `(1, Amit)`, `(2, Rahul)`, `(3, Amit)`,
  `(4, Neha)`. No subject column is copied here.
- **Result:** the repeated subject/instructor pairs are gone; both new tables are
  in BCNF.


Step 4: Reconstruct the original information
SELECT
    si.student_id,
    ins.subject,
    si.instructor
FROM student_instructor si
JOIN instructor_subject ins
    ON si.instructor = ins.instructor;

### Step 4 — reconstruction query

- **Command:** joins `student_instructor` to `instructor_subject` on `instructor`
  and returns `student_id`, `subject`, `instructor`.
- **Why:** proves that the original information is still available after the
  split — `subject` is fetched from the lookup table instead of being stored again
  for every student.
- **Result:** the same five rows as the original sample. Keeping the original
  `student_subject_instructor` table would still violate BCNF; the fix is the
  decomposed schema, not this query.

## Where this leaves us

- `instructor_subject`: `instructor` (PK) and `subject` (UNIQUE) are both candidate
  keys, so every determinant is a superkey.
- `student_instructor`: the composite key `(student_id, instructor)` is the only
  determinant, so it is in BCNF.
- The repeated `Java/Rahul` and `SQL/Amit` pairs are stored once, which removes the
  update and insert anomalies described above.
- BCNF is stronger than 3NF: every BCNF table is also in 3NF, but a 3NF table can
  still fail BCNF when a non-key column determines part of a candidate key.
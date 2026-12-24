

Read Notes 2 to 8 first.

## Part 0: Words you need first

**Database**: organized storage of data.

**MySQL**: the database program you use.

**SQL**: the language used to give orders to the database.

**Table**: data arranged in **rows** and **columns**. One row is one person. One column is one kind of information, such as email.

**Schema**: the plan of the database: its tables and columns.

**Query**: one order or question in SQL.

**MySQLi**: the PHP tool for talking to MySQL. The "i" means improved.

**CRUD**: **C**reate, **R**ead, **U**pdate, **D**elete. The four basic jobs with data.

**phpMyAdmin**: a web page where you can see and manage your databases.

SQL words are usually written in capital letters. A `;` ends each order.

## Part 1: database.sql

### 1.1 Create the database

```sql
CREATE DATABASE IF NOT EXISTS student_registration_final
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE student_registration_final;
```

1. `CREATE DATABASE` makes a new database. The `_` is an underscore.
2. `IF NOT EXISTS` means only make it if it is not there, so no error.
3. `CHARACTER SET utf8mb4` lets it store all languages, including Bangla, and emoji.
4. `COLLATE` sets the rules for comparing and sorting text. `ci` means "case insensitive": `A` and `a` count as equal.
5. `USE` picks this database for the next orders.

### 1.2 Create the table

```sql
CREATE TABLE IF NOT EXISTS people (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    id_number     VARCHAR(50)  NOT NULL UNIQUE,
    username      VARCHAR(50)  NOT NULL UNIQUE,
    name          VARCHAR(100),
    email         VARCHAR(254),
    password_hash VARCHAR(255),
    website       VARCHAR(255) DEFAULT '',
    comment       VARCHAR(500) DEFAULT '',
    gender        VARCHAR(10),
    photo         VARCHAR(100) DEFAULT '',
    role          VARCHAR(10)  NOT NULL DEFAULT 'student'
);
```

The words:

1. `INT`: a whole number.
2. `VARCHAR(50)`: text of up to 50 characters.
3. `AUTO_INCREMENT`: the database gives 1, 2, 3 by itself.
4. `PRIMARY KEY`: the main ID of a row. It is always different for each row.
5. `NOT NULL`: must have a value.
6. `UNIQUE`: no two rows may have the same value.
7. `DEFAULT`: the value used when none is given.

`id` is the inner record number. `id_number` is the student ID that people use.

### 1.3 Add the first admin

```sql
INSERT IGNORE INTO people (id_number, username, name, email, password_hash, gender, role)
VALUES ('ADMIN001', 'admin', 'Administrator', 'admin@example.com',
        '$2y$10$yATPQtJep0HL0wlXjylOPugqIPrGEwBmsLbOGF0IxULUMtnturThK',
        'other', 'admin');
```

1. `INSERT INTO` adds a row. The first list is the columns, `VALUES` is the data.
2. `IGNORE` means: if `admin` already exists, skip it quietly.
3. The long text is the hash of `admin123` (Note 8). The plain password is never stored.
4. The role is `admin`.

This is called **seeding**: putting starting data in. `admin123` is weak, so it is only for learning.

## Part 2: Connection (Model/Database.php)

A **connection** is the open line between PHP and MySQL.

```php
<?php
mysqli_report(MYSQLI_REPORT_OFF);

$conn = new mysqli("localhost", "root", "", "student_registration_final");

if ($conn->connect_error) {
    http_response_code(500);
    die("Database connection failed.");
}

$conn->set_charset("utf8mb4");
```

Line by line:

1. By default, new PHP versions **throw an exception** (a sudden error object that stops the code unless caught). `MYSQLI_REPORT_OFF` turns that off, so we check problems ourselves with `if`.
2. `new mysqli(...)` makes a connection **object** (a thing with data and functions, Note 5). The four values are: **host** (where MySQL is; `localhost` is this computer), **user** (`root`, the main XAMPP user), **password** (empty), and the database name.
3. `connect_error` holds a message if it failed. `500` means server problem.
4. `set_charset` makes sure text such as Bangla travels correctly.

## Part 3: Prepared statements

### 3.1 SQL injection

**SQL injection** is when a user types SQL into a box and it becomes part of your order.

```php
$sql = "SELECT * FROM people WHERE username = '$username'";   // UNSAFE
```

If someone types `' OR '1'='1` the order becomes:

```sql
SELECT * FROM people WHERE username = '' OR '1'='1'
```

`'1'='1'` is always true, so it returns **everyone**. (`*` means all columns.)

### 3.2 Which to use

1. `$conn->query(...)`: only for fixed SQL with **no** user input.
2. `$conn->prepare(...)`: whenever there is **any** user input.

### 3.3 The steps

```php
$stmt = $conn->prepare("SELECT id FROM people WHERE username = ?");
$stmt->bind_param("s", $username);
$stmt->execute();
$result = $stmt->get_result();
$row = $result->fetch_assoc();
$stmt->close();
```

1. `prepare`: send the SQL with `?` slots. A **placeholder** is another word for slot.
2. `bind_param`: fill the slots. The database treats them as plain data, never as orders.
3. `execute`: run.
4. `get_result`: get the found rows (a `mysqli_result`). It needs `mysqlnd`, a PHP part that XAMPP normally has.
5. `fetch_assoc`: take one row as an associative array.
6. `close`: finish.

`$result->num_rows` tells how many rows were found.

### 3.4 Type letters

1. `s`: string (text)
2. `i`: integer (whole number)
3. `d`: double (number with a point)

One letter for each `?`, in the same order. `"ssi"` means text, text, integer.

## Part 4: CRUD (Model/Student.php)

Top of the file:

```php
<?php
require_once __DIR__ . "/Database.php";

function databaseError() {
    http_response_code(500);
    die("Database error.");
}
```

`databaseError` is one small helper for all database problems.

### 4.1 Create

```php
function registerStudent($studentID, $username, $name, $email, $passwordHash,
                         $website, $comment, $gender, $photo) {
    global $conn;
    $stmt = $conn->prepare(
        "INSERT INTO people (id_number, username, name, email, password_hash,
                             website, comment, gender, photo)
         VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)"
    );
    if (!$stmt) {
        databaseError();
    }
    $stmt->bind_param("sssssssss", $studentID, $username, $name, $email,
                      $passwordHash, $website, $comment, $gender, $photo);
    $ok = $stmt->execute();
    $stmt->close();
    return $ok;
}
```

1. Nine columns, nine `?`, nine `s`.
2. `role` is left out, so it becomes `student`. A user cannot make himself admin.
3. It returns `true` or `false`. On `false`, the Controller deletes the uploaded photo (Note 6).
4. The Controller gives it the **hash**, never the plain password.

### 4.2 Duplicate checks

A **duplicate** is a value that is already saved.

```php
function matchingRecordExists($stmt) {
    if (!$stmt->execute()) {
        databaseError();
    }
    $exists = $stmt->get_result()->num_rows > 0;
    $stmt->close();
    return $exists;
}

function studentIdExists($studentID) {
    global $conn;
    $stmt = $conn->prepare("SELECT id FROM people WHERE id_number = ?");
    if (!$stmt) {
        databaseError();
    }
    $stmt->bind_param("s", $studentID);
    return matchingRecordExists($stmt);
}

function usernameExists($username) {
    global $conn;
    $stmt = $conn->prepare("SELECT id FROM people WHERE username = ?");
    if (!$stmt) {
        databaseError();
    }
    $stmt->bind_param("s", $username);
    return matchingRecordExists($stmt);
}
```

`WHERE` means "only rows where this is true". If at least one row is found, the value is taken. The shared function saves repeating the same lines.

### 4.3 Read all and search

```php
function getStudents($search = "") {
    global $conn;

    if ($search === "") {
        $result = $conn->query(
            "SELECT id, name, id_number FROM people WHERE role = 'student' ORDER BY id"
        );
        if (!$result) {
            databaseError();
        }
        return $result;
    }

    $pattern = "%" . $search . "%";
    $stmt = $conn->prepare(
        "SELECT id, name, id_number FROM people
         WHERE role = 'student' AND (name LIKE ? OR id_number LIKE ?)
         ORDER BY id"
    );
    if (!$stmt) {
        databaseError();
    }
    $stmt->bind_param("ss", $pattern, $pattern);
    if (!$stmt->execute()) {
        databaseError();
    }
    $result = $stmt->get_result();
    $stmt->close();
    return $result;
}
```

1. `ORDER BY id` sorts by ID.
2. No search: fixed SQL, so `query` is fine.
3. `LIKE` finds text that looks similar. `%` means "any characters here". So `%rah%` finds `Rahim` and `Abrahim`.
4. Search has user input, so it is prepared. The pattern is used twice: name or ID.

Showing the rows:

```php
$result = getStudents();
while ($row = $result->fetch_assoc()) {
    echo "<p>" . htmlspecialchars($row["name"]) . "</p>";
}
```

### 4.4 Read one

```php
function getStudent($id) {
    global $conn;
    $stmt = $conn->prepare("SELECT * FROM people WHERE id = ? AND role = 'student'");
    if (!$stmt) {
        databaseError();
    }
    $stmt->bind_param("i", $id);
    if (!$stmt->execute()) {
        databaseError();
    }
    $student = $stmt->get_result()->fetch_assoc();
    $stmt->close();
    return $student;
}
```

It returns one row, or `null` if not found.

### 4.5 Update

```php
function updateStudent($id, $name, $studentID) {
    global $conn;
    $stmt = $conn->prepare(
        "UPDATE people SET name = ?, id_number = ? WHERE id = ? AND role = 'student'"
    );
    if (!$stmt) {
        databaseError();
    }
    $stmt->bind_param("ssi", $name, $studentID, $id);
    $ok = $stmt->execute();
    $stmt->close();
    return $ok;
}
```

`UPDATE ... SET` changes values. **Without `WHERE`, every row changes.**

### 4.6 Delete

```php
function deleteStudent($id) {
    global $conn;
    $stmt = $conn->prepare("DELETE FROM people WHERE id = ? AND role = 'student'");
    if (!$stmt) {
        databaseError();
    }
    $stmt->bind_param("i", $id);
    $ok = $stmt->execute();
    $stmt->close();
    return $ok;
}
```

`DELETE FROM` removes rows. Again, without `WHERE` everything goes.

`AND role = 'student'` protects the admin account from being read, changed or deleted here.

## Part 5: Safe update and delete pages

`requireAdmin()`, `postOnly()`, `csrfToken()` and `e()` come from `auth.php` (Note 8).

**PRG** (Post, Redirect, Get) means: after saving, send the browser to a normal page, so Refresh does not repeat the action.

### 5.1 Update

Step 1: a normal link (GET) opens the edit page.

```html
<a href="../View/update.php?id=5">Edit</a>
```

Step 2: `View/update.php`

```php
<?php
require_once __DIR__ . "/../auth.php";
require_once __DIR__ . "/../Model/Student.php";
requireAdmin();

$id = filter_var($_GET["id"] ?? "", FILTER_VALIDATE_INT);
if ($id === false || $id <= 0) {
    die("Invalid ID.");
}
$student = getStudent($id);
if (!$student) {
    die("Student not found.");
}
include __DIR__ . "/header.php";
?>
<form action="../Controller/update.php?id=<?= $id ?>" method="post">
    <input type="hidden" name="csrf" value="<?= e(csrfToken()) ?>">
    <input type="text" name="StudentName" value="<?= e($student["name"]) ?>">
    <input type="text" name="StudentID" value="<?= e($student["id_number"]) ?>">
    <button type="submit">Save</button>
</form>
<?php include __DIR__ . "/footer.php"; ?>
```

It checks you are admin, checks the ID is a positive whole number, finds the student and fills the form.

Step 3: `Controller/update.php`

```php
<?php
require_once __DIR__ . "/../auth.php";
require_once __DIR__ . "/../Model/Student.php";
requireAdmin();
postOnly();

$id = filter_var($_GET["id"] ?? "", FILTER_VALIDATE_INT);
if ($id === false || $id <= 0 || !getStudent($id)) {
    die("Invalid ID.");
}

$name = $_POST["StudentName"] ?? "";
$name = is_string($name) ? trim($name) : "";
$studentID = $_POST["StudentID"] ?? "";
$studentID = is_string($studentID) ? trim($studentID) : "";

if ($name === "" || strlen($name) > 100 || !preg_match("/^[A-Za-z0-9-]{1,50}$/", $studentID)) {
    die("Invalid name or student ID.");
}

if (!updateStudent($id, $name, $studentID)) {
    die("Update failed. The ID may already be used.");
}

$_SESSION["DashboardMessage"] = "Student updated.";
header("Location: ../View/dashboard.php");
exit;
```

Check admin, check POST and token, validate again, save, leave a flash message, redirect. Your course code may show errors in the form instead of using `die`.

### 5.2 Delete

**Never** delete with a GET link. A link can be opened by accident, or by a bad website.

```php
<form action="../Controller/delete.php" method="post"
      onsubmit="return confirm('Delete this student?')">
    <input type="hidden" name="csrf" value="<?= e(csrfToken()) ?>">
    <input type="hidden" name="id" value="<?= e($row["id"]) ?>">
    <button type="submit">Delete</button>
</form>
```

`confirm` shows a box with OK and Cancel. Cancel gives `false`, which stops the form. Each student row gets its own form.

`Controller/delete.php`:

```php
<?php
require_once __DIR__ . "/../auth.php";
require_once __DIR__ . "/../Model/Student.php";
requireAdmin();
postOnly();

$id = filter_var($_POST["id"] ?? "", FILTER_VALIDATE_INT);
if ($id === false || $id <= 0 || !getStudent($id)) {
    die("Invalid ID.");
}

if (!deleteStudent($id)) {
    die("Delete failed.");
}

$_SESSION["DashboardMessage"] = "Student deleted.";
header("Location: ../View/dashboard.php");
exit;
```

## Part 6: How this links to other notes

1. `Controller/validate.php` calls the duplicate checks and `registerStudent`.
2. The dashboard and live search (Note 10) call `getStudents`.
3. A student's dashboard calls `getStudent($_SESSION["LoggedInId"])` to show only their own profile.

## Quiz

1. What does CRUD stand for?
2. What does `PRIMARY KEY` mean?
3. What does `UNIQUE` do?
4. What is the default `role`?
5. Why `utf8mb4`?
6. What are the four values given to `new mysqli`?
7. What is SQL injection?
8. When may you use `query` instead of `prepare`?
9. Name the steps of a prepared statement.
10. What do `s`, `i` and `d` mean?
11. What does `num_rows > 0` tell you?
12. What does `%` mean in `LIKE`?
13. Why does `registerStudent` leave out `role`?
14. What happens with `DELETE FROM people;` and no `WHERE`?
15. Why add `AND role = 'student'`?
16. Why is delete a POST form and not a link?
17. What is PRG?
18. Write SQL to get the name of the student with `id` 3.
19. Write the `bind_param` line for two strings `$a` and `$b` and one integer `$c`.

## Answers

1. Create, Read, Update, Delete.
2. The main ID, different for every row.
3. Stops repeated values.
4. `student`
5. To store all languages and emoji.
6. Host, user, password, database name.
7. Typed text becoming part of the SQL order.
8. Only when there is no user input.
9. prepare, bind_param, execute, get the result if reading, close.
10. String, integer, double.
11. At least one matching row exists.
12. Any characters.
13. So the default `student` applies.
14. Every row is deleted.
15. To protect the admin account.
16. Links can be triggered by accident or by another website.
17. Post, Redirect, Get.
18. `SELECT name FROM people WHERE id = 3;`
19. `$stmt->bind_param("ssi", $a, $b, $c);`
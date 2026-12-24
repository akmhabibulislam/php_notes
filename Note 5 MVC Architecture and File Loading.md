

Read Notes 2, 3 and 4 first.

## Part 0: Words you need first

**Folder**: a box that holds files.

**Project**: all the folders and files of one website.

**Architecture**: the plan for how the parts of a program are arranged.

**MVC**: a plan with three parts, **Model**, **View** and **Controller**.

**Concern**: one job or topic. **Separation of concerns** means each file looks after one kind of job.

**Request**: the browser asking the server for something.

**Database**: an organized store of data. **SQL** is the language used to give orders to a database.

## Part 1: Why split the files?

You could put the form, the checks and the database code all in one file. It works, but it becomes long and hard to fix.

Think of a restaurant:

1. **View** is the table and menu: what the customer sees.
2. **Controller** is the waiter: takes the order, checks it, decides what happens.
3. **Model** is the kitchen: works with the food (your data).

The story of one request:

1. The user fills a form in a **View**.
2. The form goes to a **Controller**.
3. The Controller checks the data.
4. The Controller asks a **Model** to save or find data.
5. The Controller shows a View or sends the user to another page.

## Part 2: The folder structure

```
StudentRegistration_Final/
    auth.php
    database.sql
    Model/
        Database.php
        Student.php
        Authentication.php
    View/
        header.php
        footer.php
        register.php
        login.php
        dashboard.php
        update.php
        success.php
    Controller/
        validate.php
        (other controller files)
    assets/
        style.css
        validation.js
    uploads/
        .htaccess
```

### Model/

Holds data work.

1. `Database.php` opens the connection to the database.
2. `Student.php` holds functions that add, read, change and delete students.
3. `Authentication.php` checks login details. **Authentication** means checking who someone is.
4. A data class such as `Registration` also belongs here (Part 4).

### View/

Holds what people see: forms, tables and page parts.

1. `header.php` is the top part that every page shares, such as the menu.
2. `footer.php` is the bottom part.
3. `register.php`, `login.php`, `dashboard.php`, `update.php`, `success.php` are pages. A **dashboard** is the main page you see after logging in.

### Controller/

Holds files that handle requests: they check data, **redirect** (send the browser to another page), or answer with **JSON** (a simple text format for data). A file that only answers with data is called an **API endpoint**. An **endpoint** is one address that a program can call.

### assets/

Extra files: `style.css` (looks) and `validation.js` (browser checks).

### uploads/

Files sent by users, plus `.htaccess`, a settings file for the server (Note 6).

### Root files

The **root** is the top folder of the project.

1. `auth.php` is a shared **helper**: a file of small functions used in many places.
2. `database.sql` holds the **schema**: the SQL that creates the database and its tables.

## Part 3: Bringing one file into another

To **include** a file means PHP reads it and runs it at that spot.

### 3.1 **DIR**

A **path** is the written route to a file. A **relative path** starts from where you are now.

`__DIR__` is a **magic constant**. A **constant** is a value that you cannot change. "Magic" means PHP fills it in for you. It holds the full path of the folder of **the file where it is written**.

```php
require_once __DIR__ . "/../Model/Student.php";
```

Suppose this line is in `Controller/validate.php`.

1. `__DIR__` is the `Controller` folder.
2. `.` joins text.
3. `/..` means go up one folder, to the root.
4. `/Model/Student.php` goes down into `Model`.

Why use it? Without `__DIR__`, PHP may start looking from a different folder, and the file is not found.

### 3.2 include

```php
include __DIR__ . "/header.php";
```

If the file is missing, PHP shows a **warning** (a problem message) and **keeps going**. Used for `header.php` and `footer.php`, because a page without a menu can still work.

### 3.3 require

```php
require __DIR__ . "/../View/register.php";
```

If the file is missing, PHP gives a **fatal error** and **stops**. Fatal means the program cannot continue. Used for Views and **guards** (checks that protect a page).

### 3.4 require_once

```php
require_once __DIR__ . "/../auth.php";
```

Like `require`, but if the file was already loaded, it does not load it again. **Load** means bring in. Used for `auth.php`, `Database.php` and Models.

Why? A function cannot be made twice. Loading a functions file two times gives a fatal error.

Easy memory:

1. `include`: nice to have.
2. `require`: must have.
3. `require_once`: must have, one time only.

## Part 4: Basic OOP

**OOP** means Object Oriented Programming: a way of grouping related data and functions.

A **class** is a plan. An **object** is a real thing made from the plan. A blank admission form is like a class. One filled form is like an object.

A **property** is a variable that belongs to an object.

### 4.1 The class

```php
<?php
class Registration
{
    public $studentName;
    public $studentID;

    public function __construct($studentName, $studentID)
    {
        $this->studentName = $studentName;
        $this->studentID = $studentID;
    }
}
```

Line by line:

1. `class Registration` makes a plan called `Registration`.
2. `public $studentName;` is a property. **public** means code outside the class may use it.
3. A function inside a class is called a **method**. (This is a different meaning from the GET and POST "method" in Note 3.)
4. `__construct` is a special method. It runs by itself when a new object is made. It is called the **constructor**. It starts with two underscores.
5. `$this` means "this very object".
6. `->` means "the thing that belongs to". So `$this->studentName` is this object's name.
7. `$this->studentName = $studentName;` copies the incoming value into the object.

### 4.2 Making and reading an object

```php
$registration = new Registration("Rahim", "101");

echo $registration->studentName;   // Rahim
echo $registration->studentID;     // 101
```

1. `new` makes an object.
2. The two values go into the constructor.
3. To read, write the object, then `->`, then the property name **without** `$`.

## Part 5: Showing a page or redirecting

There are two ways for a Controller to move on.

### 5.1 Rendering with require

**Render** means build and show a page.

```php
require __DIR__ . "/../View/register.php";
```

This is the **same request**. So the View can use `$errors` and the typed values. Use it when the form has mistakes.

### 5.2 Redirecting

```php
header("Location: ../View/login.php");
exit;
```

`header()` sends a hidden note telling the browser to go elsewhere. The browser then makes a **new GET request**. All normal PHP variables from before are gone. `exit` stops the file.

### 5.3 PRG: Post, Redirect, Get

The problem: after a POST, if the user presses **Refresh** (reload the page), the browser may send the POST again. The student may be saved twice, or a photo uploaded twice.

The fix:

1. **Post**: the form is sent and saved.
2. **Redirect**: the server sends the browser to another page.
3. **Get**: the browser opens that page normally.

Now Refresh only repeats the harmless GET.

Easy rule:

1. Errors: `require` the View.
2. Success: redirect.

### 5.4 Passing a message across a redirect

Variables are lost after a redirect. So we store a short message in the **session**, a memory box the server keeps for one visitor (Note 7). Examples in your course: `$_SESSION["LoginError"]`, `$_SESSION["LoginMessage"]`, `$_SESSION["DashboardMessage"]`. A message shown once and then removed is a **flash message**.

### 5.5 Guarding result pages

A result View needs data from the Controller. If someone types its address directly, there is no data.

```php
<?php
if (!isset($registration)) {
    header("Location: register.php");
    exit;
}
?>
<p>Welcome, <?= e($registration->studentName) ?></p>
```

1. `isset` asks: does `$registration` exist?
2. `!` means not.
3. If it does not exist, go to the register page and stop.
4. `e()` (Note 3) makes the text safe to show. It must be loaded before this line runs.

## Part 6: How this links to other notes

1. Login, database work and search (Notes 8, 9, 10) all follow these folders.
2. Flash messages are explained in Note 7.
3. Sticky forms (Note 4) work because `require` keeps the variables.

## Quiz

1. What do M, V and C stand for?
2. Which part shows the form?
3. Which part checks the data and decides what to do?
4. Where does SQL code for students go?
5. What is `database.sql` for?
6. What does `__DIR__` hold?
7. What does `/..` mean?
8. What happens if an `include` file is missing?
9. What happens if a `require` file is missing?
10. Why use `require_once` for a functions file?
11. What is a class? What is an object?
12. When does `__construct` run?
13. What is `$this`?
14. How do you read property `studentID` from `$registration`?
15. Does `require` of a View keep `$errors`?
16. Does a redirect keep `$errors`?
17. What problem does PRG solve?
18. How can a message survive a redirect?
19. Why guard `success.php`?
20. Write a class `Book` with one public property `title` set by a constructor.

## Answers

1. Model, View, Controller.
2. View.
3. Controller.
4. `Model/Student.php`
5. It creates the database and tables.
6. The folder of the file it is written in.
7. Go up one folder.
8. A warning, and the code continues.
9. A fatal error, and the code stops.
10. So the functions are not made twice.
11. A class is a plan. An object is a thing made from the plan.
12. When `new` makes an object.
13. The current object.
14. `$registration->studentID`
15. Yes.
16. No.
17. The form being sent again on Refresh.
18. Store it in the session.
19. Someone may open it directly with no data.
20. `class Book { public $title; public function __construct($title) { $this->title = $title; } }`


Read Notes 2 and 3 first.

## Part 0: Words you need first

**Validation**: checking that what the user typed is correct before we accept it.

**Rule**: a condition the data must follow, such as "name is needed".

**Server side validation**: checking with PHP on the server.

**Client side validation**: checking with JavaScript in the browser.

**Controller**: the PHP file that receives the form and decides what to do.

**View**: the file that shows the page, including the form.

**Model**: the file with functions that talk to the database.

A quick reminder: `$_POST` is the PHP array holding form data. `e()` makes text safe to show. `textInput()` reads a field and removes outer spaces.

```php
function e($value) {
    return htmlspecialchars((string) $value, ENT_QUOTES, "UTF-8");
}

function textInput($source, $key) {
    $value = $source[$key] ?? "";
    return is_string($value) ? trim($value) : "";
}
```

## Part 1: The PHP pattern

A **pattern** here means a way of writing code that you repeat again and again.

```php
$errors = [];                                   // step 1

$studentName = textInput($_POST, "StudentName"); // step 2

if ($studentName === "") {                      // step 3
    $errors["StudentName"] = "Name is required.";
}

if (empty($errors)) {                           // step 4
    // all good: save the data
} else {
    // problem: show the form again
}
```

1. Start with an empty list of errors.
2. Read the field.
3. If a rule is broken, write a message under that field's name.
4. If the list is still empty, everything passed.

**Required** means it must be filled. **Optional** means it may be left empty.

## Part 2: Regex, very slowly

**Regex** is a way to describe a pattern of text. `preg_match(pattern, text)` gives `1` if the text fits, and `0` if it does not.

Symbols you need:

1. `/ /` mark the start and end of the pattern.
2. `^` means "from the very start of the text".
3. `$` means "up to the very end". (A line break at the very end can still slip past it, so we trim first.)
4. `[ ]` means "one character from this set".
5. `A-Z` inside the set means any capital letter from A to Z. `a-z` small letters. `0-9` digits. A **digit** is one of 0 to 9.
6. `{3,50}` means "from 3 to 50 times".
7. `+` means "one or more times".

Example: `/^[0-9]{4}$/` means "exactly four digits". `2026` fits. `20a6` does not.

## Part 3: Rules for each field

`||` means OR. `!` means NOT.

### 3.1 Name

Rules: required, at most 100, only letters, spaces, `'` and `-`.

```php
if ($studentName === "") {
    $errors["StudentName"] = "Name is required.";
} elseif (strlen($studentName) > 100) {
    $errors["StudentName"] = "Name is too long.";
} elseif (!preg_match("/^[\p{L} '-]+$/u", $studentName)) {
    $errors["StudentName"] = "Name has characters that are not allowed.";
}
```

The pattern piece by piece:

1. `\p{L}` means any letter from any language.
2. The space, `'` and `-` are also allowed (names like O'Neil).
3. `+` one or more of them.
4. `u` after the last `/` means "read the text as Unicode". **Unicode** is the world list of characters for all languages.

`elseif` means only the **first** broken rule gives a message.

Two things to know. `strlen` counts bytes, not letters. Also, `\p{L}` does not include the small vowel marks of Bangla (such as the ি sign), so a name typed in Bangla script can be rejected by this course pattern.

### 3.2 Student ID

Rules: 1 to 50 characters, only letters, digits and `-`. Must not already be used.

```php
$studentID = textInput($_POST, "StudentID");

if (!preg_match("/^[A-Za-z0-9-]{1,50}$/", $studentID)) {
    $errors["StudentID"] = "Use 1 to 50 letters, numbers or hyphens.";
} elseif (studentIdExists($studentID)) {
    $errors["StudentID"] = "This ID is already used.";
}
```

1. The `-` at the **end** of the set means a real hyphen sign, not a range.
2. An empty ID fails too, because at least 1 character is needed.
3. `studentIdExists()` is a Model function. It looks in the database and returns `true` or `false`. A value that is already saved is a **duplicate**. You write this function in Note 9.

### 3.3 Username

Rules: 3 to 50 characters, letters, digits and `_`. Must be new.

```php
$studentUsername = textInput($_POST, "StudentUsername");

if (!preg_match("/^[A-Za-z0-9_]{3,50}$/", $studentUsername)) {
    $errors["StudentUsername"] = "Use 3 to 50 letters, numbers or underscores.";
} elseif (usernameExists($studentUsername)) {
    $errors["StudentUsername"] = "This username is taken.";
}
```

A **username** is the name you use to log in.

### 3.4 Email

```php
$studentEmail = textInput($_POST, "StudentEmail");

if ($studentEmail === "") {
    $errors["StudentEmail"] = "Email is required.";
} elseif (strlen($studentEmail) > 254 ||
          !filter_var($studentEmail, FILTER_VALIDATE_EMAIL)) {
    $errors["StudentEmail"] = "Enter a valid email.";
}
```

`filter_var` with `FILTER_VALIDATE_EMAIL` checks the **format** (the shape, like `a@b.com`). It does not check that the mailbox really exists.

**Valid** means passes the rules.

### 3.5 Password

```php
$studentPassword = $_POST["StudentPassword"] ?? "";

if (!is_string($studentPassword)) {
    $errors["StudentPassword"] = "Invalid password.";
} elseif (strlen($studentPassword) < 6) {
    $errors["StudentPassword"] = "At least 6 characters.";
} elseif (strlen($studentPassword) > 72) {
    $errors["StudentPassword"] = "Password is too long.";
} elseif (strpos($studentPassword, "\0") !== false) {
    $errors["StudentPassword"] = "Password has a character that is not allowed.";
}
```

1. We do **not** use `trim`. Spaces can be part of a password.
2. `is_string` makes sure it is text.
3. At least 6.
4. At most 72 **bytes**. The course stores passwords using **bcrypt**, a method that scrambles a password. Bcrypt only reads the first 72 bytes.
5. `"\0"` is the **null byte**: an invisible character with value zero. It can cut a password short, so we reject it. `strpos` looks for it, and `!== false` means "it was found".

### 3.6 Website (optional)

```php
$studentWebsite = textInput($_POST, "StudentWebsite");

if ($studentWebsite !== "") {
    if (strlen($studentWebsite) > 255 ||
        !filter_var($studentWebsite, FILTER_VALIDATE_URL)) {
        $errors["StudentWebsite"] = "Enter a valid URL.";
    }
}
```

The outer `if` means: check **only if** something was typed. A valid example is `https://example.com`.

### 3.7 Comment (optional)

```php
$studentComment = textInput($_POST, "StudentComment");

if (strlen($studentComment) > 500) {
    $errors["StudentComment"] = "Comment is too long.";
}
```

### 3.8 Gender (radio)

```php
$studentGender = textInput($_POST, "StudentGender");

if (!in_array($studentGender, ["male", "female", "other"], true)) {
    $errors["StudentGender"] = "Choose a gender.";
}
```

An **allow list** is the list of the only values we accept. Even radio buttons must be checked, because a user can change their values in the browser.

### 3.9 Record ID

An ID that comes in a URL or hidden input, such as `update.php?id=5`.

```php
$rawId = $_GET["id"] ?? "";
$id = filter_var($rawId, FILTER_VALIDATE_INT);

if ($id === false || $id <= 0) {
    die("Invalid ID.");
}
```

1. **Raw** means not checked yet.
2. `FILTER_VALIDATE_INT` gives the integer, or `false` if it is not a whole number.
3. Database IDs start at 1, so 0 and negative numbers (below zero) are wrong.

## Part 4: Sticky forms and inline errors

**Sticky form**: after an error, what you typed is still there.

**Inline error**: the message appears right beside its field.

### 4.1 How the Controller shows the View

```php
if (!empty($errors)) {
    require __DIR__ . "/../View/register.php";
    exit;
}
```

1. `require` means "bring that file in and run it here".
2. `__DIR__` means "the folder of this file".
3. Because it happens in the **same request**, the View can still use `$errors` and `$studentName`.

### 4.2 Prepare the variables in the View

The View also opens on the first visit, when nothing exists yet. So set defaults at the top. (`e()` must also be available in the View.)

```php
<?php
$studentName    = $studentName ?? "";
$studentComment = $studentComment ?? "";
$studentGender  = $studentGender ?? "";
$errors         = $errors ?? [];
?>
```

### 4.3 Refill and show errors

```html
<input type="text" id="name" name="StudentName" value="<?= e($studentName) ?>">
<span class="error"><?= e($errors["StudentName"] ?? "") ?></span>

<textarea id="comment" name="StudentComment"><?= e($studentComment) ?></textarea>

<input type="radio" name="StudentGender" value="male"
    <?= $studentGender === "male" ? "checked" : "" ?>> Male
<input type="radio" name="StudentGender" value="female"
    <?= $studentGender === "female" ? "checked" : "" ?>> Female
```

1. Text box: refill through `value`.
2. `<span>` is a small holder for a bit of text. `class="error"` is a group name that CSS can use to color it red.
3. `?? ""` shows nothing when that field has no error.
4. Textarea: refill **between** the tags.
5. Radio: the ternary adds `checked` to the one chosen before.

**Never** refill a password (it would be written into the page code) or a file input (browsers do not allow it).

## Part 5: JavaScript validation

### 5.1 JavaScript basics

```js
const name = "Rahim";   // a box that cannot be given a new value
let count = 0;          // a box that can change
count = 1;

function sayHi() {      // a function, like in PHP
    return "Hi";
}
```

1. No `$` before names.
2. `//` starts a comment.
3. `===`, `!==`, `!`, `if` and `else` work like in PHP.
4. JS calls a list an array too: `const errors = [];`
5. `errors.push("x")` adds to the end. The dot here means "use something belonging to this". (In PHP the dot joins text. In JS, `+` joins text.)
6. `errors.join(" ")` makes one string, with a space between items.
7. `errors.length` is the number of items.

### 5.2 Reading the page

```js
const studentName = document.getElementById("name").value.trim();
```

Read it from left to right:

1. `document`: the page.
2. `getElementById("name")`: find the element with `id="name"`.
3. `.value`: what is typed in it.
4. `.trim()`: remove outer spaces.

For radio buttons:

```js
const gender = document.querySelector('input[name="StudentGender"]:checked');
```

`querySelector` finds the first element that fits a description. This one says: an `input`, whose name is `StudentGender`, that is `checked`. If none is picked, the answer is `null`.

### 5.3 Testing a pattern

```js
/^[A-Za-z0-9_]{3,50}$/.test(username)   // true or false
```

`.test(...)` is the JS version of `preg_match`. No quote marks around the pattern.

### 5.4 The full function

File `assets/validation.js`:

```js
function validateForm() {
    const errors = [];

    const name = document.getElementById("name").value.trim();
    const studentID = document.getElementById("studentID").value.trim();
    const username = document.getElementById("username").value.trim();
    const email = document.getElementById("email").value.trim();
    const gender = document.querySelector('input[name="StudentGender"]:checked');

    if (name === "") {
        errors.push("Name is required.");
    }
    if (!/^[A-Za-z0-9-]{1,50}$/.test(studentID)) {
        errors.push("Student ID is not valid.");
    }
    if (!/^[A-Za-z0-9_]{3,50}$/.test(username)) {
        errors.push("Username is not valid.");
    }
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
        errors.push("Email is not valid.");
    }
    if (gender === null) {
        errors.push("Choose a gender.");
    }

    document.getElementById("jsErrors").textContent = errors.join(" ");

    return errors.length === 0;
}
```

The email pattern: `[^\s@]` means "any character that is **not** a space or `@`" (inside `[ ]`, the `^` means not). `\.` means a real dot. So the shape is: something, `@`, something, dot, something.

The last two lines:

1. `.textContent = ...` puts plain text inside the element. It never runs code, so it is safe.
2. `errors.length === 0` is `true` when there are no errors. `true` sends the form. `false` blocks it.

### 5.5 Connect it to the page

```html
<script src="../assets/validation.js" defer></script>

<form action="../Controller/validate.php" method="post"
      onsubmit="return validateForm()" novalidate>

    <p id="jsErrors" class="error"></p>

    <input type="text" id="name" name="StudentName">
    <input type="text" id="studentID" name="StudentID">
    <input type="text" id="username" name="StudentUsername">
    <input type="email" id="email" name="StudentEmail">
    <input type="radio" name="StudentGender" value="male"> Male
    <input type="radio" name="StudentGender" value="female"> Female
    <button type="submit">Register</button>
</form>
```

Every `id` in the JS must exist in the HTML, or the function breaks. This is a short form to show the link; a real one also has labels, the other fields and the CSRF token (the secret code from Note 3).

### 5.6 Why PHP must check again

**DevTools** (developer tools, opened with `F12`) let anyone look at and change a page. They can delete `onsubmit`, or turn JavaScript off, or send a request without your page at all.

So:

1. JavaScript is for **comfort**: fast messages.
2. PHP is for **safety**: the real judge.

Use both. This is called two layers. A **layer** is one level of protection.

## Part 6: The whole journey

1. User fills the form and presses Register.
2. JS `validateForm()` checks. If bad, it shows messages and stops.
3. If good, the data goes by POST to `Controller/validate.php`.
4. PHP checks everything again and fills `$errors`.
5. If there are errors, the View is shown again with old text and messages.
6. If there are none, the data is saved (Notes 8 and 9).

The same duplicate checks are also used to warn you while typing (Note 10).

## Quiz

1. What is validation?
2. What does `$errors = [];` do?
3. How do you know all rules passed?
4. What does `{3,50}` mean in regex?
5. What do `^` and `$` do in `/^abc$/`?
6. Does `ab` pass the username pattern? Why?
7. Does `ali_99` pass the username pattern?
8. Why is there no `trim` on passwords?
9. Why is the password limit 72?
10. The website field is empty. Is that an error?
11. Why check radio values in PHP?
12. What is the third value `true` in `in_array` for?
13. What does `FILTER_VALIDATE_INT` give for `"abc"`?
14. How do you refill a textarea?
15. Which two inputs are never refilled?
16. Why does the View use `$errors ?? []`?
17. What does `document.getElementById("email").value` give?
18. What does `querySelector` give when no radio is picked?
19. What does `errors.push("x")` do?
20. What must `validateForm()` return to block the form?
21. If JS validation exists, why check in PHP too?
22. Write a PHP rule: field `$city` is required.
23. Write a regex for exactly 5 digits.

## Answers

1. Checking typed data before accepting it.
2. Makes an empty list for error messages.
3. `empty($errors)` is true.
4. From 3 to 50 times.
5. Start and end of the text, so the whole text must be `abc`.
6. No. It is shorter than 3.
7. Yes. Letters, digits and underscore, and 6 characters.
8. Spaces can be part of the password.
9. Bcrypt only reads 72 bytes.
10. No. It is optional.
11. A user can change the values.
12. Strict comparison.
13. `false`
14. Put `e($value)` between the tags.
15. Password and file.
16. On the first visit `$errors` does not exist yet.
17. The text typed in the email box.
18. `null`
19. Adds `x` to the end of the array.
20. `false`
21. JavaScript can be bypassed.
22. `if ($city === "") { $errors["city"] = "City is required."; }`
23. `/^[0-9]{5}$/`
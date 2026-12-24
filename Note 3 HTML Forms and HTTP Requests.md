

Read Note 2 first. This note explains how a person types something in the browser and how PHP receives it.

## Part 0: Words you need first

**Form**: a set of boxes and buttons on a web page that you fill in and send. A login page is a form.

**Send** or **submit**: press the button so the typed data goes to the server.

**HTTP**: the set of rules that browsers and servers use to talk. HTTP stands for HyperText Transfer Protocol. A **protocol** is an agreed way of talking.

**URL**: the address of a page, such as `http://localhost/myapp/register.php`. `localhost` means "this computer".

**CSS**: the language that controls how a page looks (colors, sizes, spacing).

**JavaScript** (short: **JS**): a programming language that runs inside the browser. PHP runs on the server. JS runs on your screen side.

**Client**: the side that asks. Here it means the browser.

## Part 1: HTML basics

**Tag**: a word inside `< >`.

**Element**: the opening tag, the content and the closing tag together, like `<p>Hello</p>`.

**Attribute**: extra information written inside the opening tag, as `name="value"`.

```html
<a href="login.php">Login</a>
```

`a` makes a link (text you can click). `href` is an attribute that says where the link goes.

### 1.1 The page skeleton

**Skeleton** means the basic frame that every page has.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Register</title>
</head>
<body>
    <nav>
        <a href="login.php">Login</a>
    </nav>
    <main>
        <h1>Register here</h1>
    </main>
</body>
</html>
```

Line by line:

1. `<!DOCTYPE html>` tells the browser "this is a modern HTML page".
2. `<html lang="en">` wraps the whole page. `lang="en"` says the language is English.
3. `<head>` holds information **about** the page. You do not see it on the page.
4. `<meta charset="UTF-8">` says which rule to use for letters, so many languages show correctly. **meta** means "information about".
5. `<meta name="viewport" ...>` makes the page fit phone screens. The **viewport** is the visible area of the screen.
6. `<title>` is the text on the browser tab.
7. `<body>` holds everything you see.
8. `<nav>` holds the menu links. **nav** is short for navigation, which means moving around.
9. `<main>` holds the main content.

### 1.2 Linking outside files

**Asset**: an extra file a page needs, such as a style file, script or picture.

```html
<link rel="stylesheet" href="../assets/style.css">
<script src="../assets/validation.js" defer></script>
```

1. The first line connects a CSS file. `rel="stylesheet"` says "this is a style file". `href` says where it is.
2. The second line connects a JavaScript file. `src` (source) says where it is.
3. `defer` means "wait until the whole page is read, then run the script". Without it, JS may look for a box that is not there yet.

`..` in a path means "go one folder up". A **path** is the written route to a file.

The page being read and ready is called the **DOM being loaded**. The **DOM** (Document Object Model) is the browser's own picture of the page, which JS can read and change.

### 1.3 The form tag

```html
<form action="../Controller/validate.php" method="post">
    ...
</form>
```

A **Controller** is a PHP file that receives a request and decides what to do. A **handler** is another word for the code that deals with it.

#### action

`action` says which file gets the data. If you leave it out, the form sends to the **same file** you are on.

#### method: GET and POST

A **method** tells the server what kind of request this is. Forms use two.

**GET** means "get me something". The data is written in the URL.

```
search.php?search=rahim&page=2
```

The part after `?` is the **query string**. It has pairs of `key=value`, joined by `&`.

**POST** means "here is some data, do something with it". The data travels in the **body** of the request. The body is the hidden inside part, not the address.

Think of GET as a **postcard** (anyone can read the address line) and POST as a **letter in an envelope**.

When to use which:

1. GET: searching and viewing. You can save or share the link.
2. POST: login, register, update, delete, file upload. Things that change data or hold secrets.

Important: POST is hidden from the address bar, but it is **not** locked. Locking data while it travels is called **encryption**, and it needs HTTPS (the locked form of HTTP).

#### enctype

```html
<form method="post" enctype="multipart/form-data">
```

**enctype** means encoding type: how the data is packed for the journey. `multipart/form-data` packs it in many parts. You **must** use it to send a file. Without it the file does not arrive.

#### onsubmit

```html
<form method="post" onsubmit="return validateForm()">
```

1. When you press submit, the browser first calls the JS function `validateForm()`.
2. If it gives back `true`, the form is sent.
3. If it gives back `false`, the form is stopped.

So it is a **gate**. Note 4 builds this function.

#### novalidate

```html
<form method="post" novalidate>
```

Browsers have their own little popup checks, such as "Please fill out this field". A **popup** is a small box that appears. `novalidate` switches them off, so your own checks do the talking.

A **field** is one box in a form.

## Part 2: Input controls

A **control** is anything you can type in or click.

### 2.1 Text, email, password

```html
<label for="name">Name</label>
<input type="text" id="name" name="StudentName">

<input type="email" name="StudentEmail">
<input type="password" name="StudentPassword">
<button type="submit">Register</button>
```

1. `<label>` is the words beside a box. `for="name"` connects it to the box with `id="name"`, so clicking the words selects the box.
2. `type="text"` is a plain box.
3. `type="email"` is a box meant for email.
4. `type="password"` shows dots instead of letters.
5. `<button type="submit">` sends the form.

### 2.2 Radio buttons

Pick **one** from several.

```html
<input type="radio" name="StudentGender" value="male"> Male
<input type="radio" name="StudentGender" value="female" checked> Female
<input type="radio" name="StudentGender" value="other"> Other
```

1. All have the **same** `name`, so only one can be picked.
2. Each has a **different** `value`. That value is what gets sent.
3. `checked` means it is already selected.

If none is picked, nothing is sent for that name.

### 2.3 Checkbox

A tick box.

```html
<input type="checkbox" name="agree" value="yes"> I agree
```

Ticked: PHP gets `agree` = `yes`. **Not ticked: PHP gets nothing at all.** The key does not exist. So check it with `isset($_POST["agree"])`. (`$_POST` is explained in Part 4.)

### 2.4 Hidden input

```html
<input type="hidden" name="id" value="7">
<input type="hidden" name="csrf" value="SECRET_CODE_HERE">
```

The user does not see it, but it is sent.

1. `id` here is the **record** number. A record is one saved row in the database. A delete form uses it to say which row to delete.
2. `csrf` carries the secret token.

Why the token? A **CSRF** attack (Cross Site Request Forgery) is when a bad website makes your browser send a form to a good website where you are already logged in. The bad website cannot know your secret token, so the good website rejects its form.

Hidden does not mean safe. A user can still see and change it.

### 2.5 File input

```html
<input type="file" name="StudentPhoto" accept="image/jpeg,image/png">
```

`accept` tells the file picker which files to show. `image/jpeg` and `image/png` are **MIME types**: standard labels for kinds of files. It is only a **hint** (a gentle suggestion). A user can still send something else, so PHP must check (Note 6).

### 2.6 Textarea

A big box for many lines.

```html
<textarea name="StudentComment">Text goes here</textarea>
```

It has no `value` attribute. The starting text goes **between** the two tags.

## Part 3: Key attributes

### 3.1 name

The label PHP uses to find the data.

```html
<input type="text" name="StudentName">
```

becomes `$_POST["StudentName"]`. Spelling and big or small letters must match exactly. **No name means the data is not sent.**

### 3.2 id

The label JavaScript uses to find one box.

```html
<input type="text" id="name" name="StudentName">
```

```js
document.getElementById("name")
```

`document` means the page. `getElementById` means "get the element with this id". Each id must be used only once on a page.

Remember: **name is for PHP, id is for JS** (and labels).

### 3.3 value

The text already in a box, or the choice that gets sent.

```html
<input type="text" name="city" value="Dhaka">
```

**Sticky** text means text that stays in the box after the form comes back (Note 4).

### 3.4 maxlength

```html
<input type="text" name="StudentName" maxlength="100">
```

The browser stops typing after 100 characters. It matches the size of the **column** in the database. A column is one kind of information in a table, such as all the names. It can be bypassed, so PHP checks again. **Bypass** means go around.

## Part 4: PHP superglobals

A **superglobal** is a ready made PHP array that you can use anywhere, even inside functions, with no `global` word.

### 4.1 $_POST

Holds data from a POST form.

```html
<form method="post">
    <input type="text" name="StudentName">
    <button type="submit">Send</button>
</form>
```

```php
<?php
$studentName = $_POST["StudentName"] ?? "";
```

1. The user types Rahim and presses Send.
2. PHP puts it in `$_POST["StudentName"]`.
3. `?? ""` gives an empty string if it is missing, for example on the first visit.

### 4.2 $_GET

Holds data from the URL.

```php
// URL: list.php?search=rahim
$search = $_GET["search"] ?? "";   // "rahim"
```

Other examples from your course: `?id=5` gives `$_GET["id"]`. `?field=username&value=rahim` gives `$_GET["field"]` and `$_GET["value"]`.

It is filled by a `method="get"` form, by links, or by typing the URL.

### 4.3 $_REQUEST

A mixed box that can hold both GET and POST data. It exists, but it is clearer to use `$_GET` or `$_POST` so you know where the data came from.

### 4.4 $_SERVER and the request method

`$_SERVER` holds information about the request and the server.

```php
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    // the form was submitted
} else {
    // a normal visit, which is GET
}
```

Clicking a link or typing a URL is always GET.

### 4.5 Guarding POST only controllers

A **guard** is a check at the door of a file.

Some files should run **only** when a form is sent. If someone types the address by hand, we stop them.

#### Way 1: redirect

**Redirect** means "go to another page instead".

```php
<?php
if ($_SERVER["REQUEST_METHOD"] !== "POST") {
    header("Location: ../View/register.php");
    exit;
}
```

1. If the request is not POST...
2. `header(...)` sends a **header**: a hidden note that travels with the response. This note says "go to this address".
3. `exit;` stops the file. Without it, the lines below would still run.

A **View** is a file that shows a page.

`header()` must run **before** anything is shown on the page, even one empty space.

#### Way 2: reply 405

A **status code** is a number in the response that says how it went. `200` means OK. `405` means **Method Not Allowed**. `403` means forbidden (you may not).

Your course has a file `auth.php` with a function `postOnly()`:

```php
function postOnly() {
    if ($_SERVER["REQUEST_METHOD"] !== "POST") {
        http_response_code(405);
        die("Method not allowed.");
    }
    checkCsrf();
}
```

1. `http_response_code(405)` sets the status code.
2. `die` shows a message and stops.
3. `checkCsrf()` is another function that checks the secret token. You build it in Note 8.

## Part 5: Output escaping and XSS

### 5.1 The danger

```php
echo $_POST["StudentName"];   // UNSAFE
```

What if someone types this as their name?

```html
<script>alert("hacked")</script>
```

The browser sees real JavaScript and runs it. (`alert` shows a popup.) This attack is called **XSS**, short for Cross Site Scripting. Real attackers can use it to act as another user.

The same danger exists for data **from the database**, because a user typed it there earlier.

### 5.2 The fix

```php
function e($value) {
    return htmlspecialchars((string) $value, ENT_QUOTES, "UTF-8");
}
```

```php
<p>Hello <?= e($studentName) ?></p>
```

It changes `<` into `&lt;` and `>` into `&gt;`. These are codes that the browser shows as the symbols themselves, without running anything.

Rule: **escape when you show**, every time.

### 5.3 Safe input helper

```php
function textInput($source, $key) {
    $value = $source[$key] ?? "";
    return is_string($value) ? trim($value) : "";
}

$studentName = textInput($_POST, "StudentName");
```

Step by step:

1. `$source` is which box to read, such as `$_POST`. `$key` is the field name.
2. Take the value, or `""` if missing.
3. A clever user can send a list instead of text. `trim` would crash on a list. **Crash** means stop with an error. So we ask `is_string`.
4. If it is text, remove outer spaces and return it. If not, return `""`.

`textInput` cleans **input** (data coming in). `e` protects **output** (data going out). You need both.

## Part 6: One full example

One file, `hello.php`:

```php
<?php
function e($value) {
    return htmlspecialchars((string) $value, ENT_QUOTES, "UTF-8");
}

$name = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $raw = $_POST["name"] ?? "";
    $name = is_string($raw) ? trim($raw) : "";
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello</title>
</head>
<body>
    <form method="post">
        <label for="name">Your name</label>
        <input type="text" id="name" name="name" value="<?= e($name) ?>">
        <button type="submit">Send</button>
    </form>

    <?php if ($name !== ""): ?>
        <p>Hello <?= e($name) ?></p>
    <?php endif; ?>
</body>
</html>
```

What happens:

1. First visit is GET. `$name` stays empty. Only the form shows.
2. You type Sumi and press Send. Now it is POST, to the same file, because there is no `action`.
3. PHP reads and cleans the name.
4. The page shows the form (with Sumi still in the box) and `Hello Sumi`.

`if (...):` with `endif;` is just another way to write `if` with `{ }`. It is easier to read inside HTML. This tiny example has no CSRF token; your course adds one to every real POST form.

## Part 7: How this links to other notes

1. `name` connects HTML to `$_POST` and `$_GET`.
2. `id` connects HTML to JavaScript (Note 4).
3. `enctype` is needed for file upload (Note 6).
4. Hidden inputs carry the token (Note 8) and the record id for delete (Note 9).
5. GET is used for search (Notes 9 and 10).

## Quiz

1. What is a form?
2. Where does GET data go? Where does POST data go?
3. Which method should a login form use?
4. What happens if `action` is left out?
5. Which attribute is needed to upload files?
6. What does `defer` do?
7. In `onsubmit="return validateForm()"`, what happens if it returns `false`?
8. What does `novalidate` do?
9. How do radio buttons know they belong together?
10. An unticked checkbox sends what?
11. Where do you put the starting text of a `<textarea>`?
12. Which attribute does PHP use: `name` or `id`?
13. `page.php?id=9` How do you read the 9?
14. Is `accept` a real security check?
15. Why write `exit;` after a redirect?
16. What does status code 405 mean?
17. What is XSS?
18. Which function stops XSS when showing text?
19. Why does `textInput` check `is_string`?
20. Is hidden input data safe from the user?
21. Write an input for an email, with name `StudentEmail` and at most 254 characters.
22. Write the line that checks if the request is POST.

## Answers

1. Boxes and buttons you fill in and send.
2. GET: in the URL. POST: in the request body.
3. POST.
4. It sends to the same file.
5. `enctype="multipart/form-data"` (with `method="post"`).
6. Makes the script wait until the page is read.
7. The form is not sent.
8. Turns off the browser's own popup checks.
9. They share the same `name`.
10. Nothing.
11. Between the opening and closing tags.
12. `name`.
13. `$_GET["id"]`
14. No. Only a hint.
15. So the rest of the file does not run.
16. Method Not Allowed.
17. An attack where typed code runs in another person's browser.
18. `htmlspecialchars`, through `e()`.
19. Because a user can send a list instead of text.
20. No. They can see and change it.
21. `<input type="email" name="StudentEmail" maxlength="254">`
22. `if ($_SERVER["REQUEST_METHOD"] === "POST") {`
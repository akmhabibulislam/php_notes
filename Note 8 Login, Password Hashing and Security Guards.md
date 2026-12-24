# Note 8: Login, Password Hashing and Security Guards

Read Notes 2 to 7 first.

## Part 0: Words you need first

**Authentication**: checking **who** you are (username and password).

**Authorization**: checking **what you may do** (for example, only an admin may delete).

**Admin**: the boss user of the website.

**Role**: the type of user, here `admin` or `student`.

**Guard**: a check at the top of a file that stops the wrong people.

**Session**: data the server keeps for one visitor, in `$_SESSION`.

**Database**: organized storage of data. It has **tables**, and each table has **rows** (one record each) and **columns** (one kind of information each). Your table is called `people`.

**Query**: a question or order sent to the database. It is written in **SQL**, the database language.

## Part 1: Password hashing

### 1.1 Never store the real password

**Plaintext** means the password exactly as typed, such as `admin123`.

If a thief steals the database and passwords are plaintext, every account is lost. People often use the same password on other sites too. So never keep it in the database, a cookie or a session.

### 1.2 Hash

A **hash** is a scrambled form of the password. It is **one way**: you cannot turn it back into the password.

```php
$hash = password_hash("admin123", PASSWORD_DEFAULT);
echo $hash;
```

The result looks like this:

```
$2y$10$yATPQtJep0HL0wlXjylOPugqIPrGEwBmsLbOGF0IxULUMtnturThK
```

1. `password_hash` makes the hash.
2. `PASSWORD_DEFAULT` means "use the method PHP recommends", which is bcrypt today.
3. A **salt** is random extra text mixed in. PHP adds it for you. So the same password gives a **different hash every time**.

### 1.3 Checking a password

Because hashes differ each time, you cannot compare two of them with `===`. Use `password_verify`.

```php
if (password_verify("admin123", $hash)) {
    echo "Correct";
} else {
    echo "Wrong";
}
```

It reads the salt from inside the stored hash, scrambles the typed password the same way, and compares. It gives `true` or `false`.

If you type a hash into PHP code, use **single quotes**. In double quotes, PHP thinks `$2y` and similar parts are variables, and the correct password gets rejected.

## Part 2: Two ways to build login

### 2.1 SimpleLogin (not MVC)

One file, `login.php`, shows the form **and** checks it.

```php
<?php
session_start();
$error = "";
$passwordHash = '$2y$10$edxPxE6EXFM4iRyH.An6i.5zh1XZG7xCKKGKtoJk.h6AfTCZ1/6e.'; // hash of secret123

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $user = $_POST["username"] ?? "";
    $pw = $_POST["password"] ?? "";

    if ($user === "student" && is_string($pw) && password_verify($pw, $passwordHash)) {
        session_regenerate_id(true);
        $_SESSION["LoggedInUsername"] = $user;
        header("Location: welcome.php");
        exit;
    }
    $error = "Wrong username or password.";
}
?>
<p><?= htmlspecialchars($error) ?></p>
<form method="post">
    <input type="text" name="username">
    <input type="password" name="password">
    <button type="submit">Login</button>
</form>
```

`welcome.php` here is just an example page name.

On failure there is **no redirect**. The same request shows the form again, so `$error` is still there. No flash message is needed.

### 2.2 MVC login

Three files:

1. `View/login.php` shows the form.
2. `Controller/loginValidation.php` checks what was sent.
3. `Model/Authentication.php` asks the database.

On failure the Controller **redirects**. Variables are lost after a redirect, so it saves `LoginError` and `LoginUsername` in the session for one time use.

## Part 3: Model/Authentication.php

### 3.1 Week 10 demo (hash written in code)

**Hardcoded** means written directly in the code.

```php
<?php
function authenticateStudent($user, $pw)
{
    $passwordHash = '$2y$10$edxPxE6EXFM4iRyH.An6i.5zh1XZG7xCKKGKtoJk.h6AfTCZ1/6e.';

    return $user === "student" && password_verify($pw, $passwordHash);
}
```

It returns `true` only if both the name and password are right.

### 3.2 Database version

```php
<?php
require_once __DIR__ . "/Database.php";

function authenticateStudent($username, $password)
{
    global $conn;

    $stmt = $conn->prepare(
        "SELECT id, username, password_hash, role FROM people WHERE username = ?"
    );
    if (!$stmt) {
        http_response_code(500);
        die("Database error.");
    }
    $stmt->bind_param("s", $username);
    if (!$stmt->execute()) {
        http_response_code(500);
        die("Database error.");
    }
    $account = $stmt->get_result()->fetch_assoc();
    $stmt->close();

    if ($account && password_verify($password, $account["password_hash"])) {
        return $account;
    }
    return null;
}
```

Step by step:

1. `global $conn;` uses the database connection made in `Database.php`.
2. `SELECT ... FROM people WHERE username = ?` means "get these columns from the `people` table, for the row with this username".
3. `?` is an empty slot. `prepare` sends the order with the slot.
4. `bind_param("s", $username)` puts the value into the slot. `"s"` means string.
5. `execute` runs it. This safe way is called a **prepared statement** (more in Note 9).
6. `fetch_assoc` gives the found row as an array, or `null` if nobody has that name.
7. Then the password is checked against the stored hash.
8. It returns the account, or `null` (nothing). `500` is the status code for a server problem.

## Part 4: auth.php and guards

`auth.php` is a shared file. Every page that needs the session loads it:

```php
require_once __DIR__ . "/../auth.php";
```

### 4.1 Start of auth.php

```php
<?php
session_set_cookie_params(["path" => "/", "httponly" => true, "samesite" => "Lax"]);
session_start();

function e($value) {
    return htmlspecialchars((string) $value, ENT_QUOTES, "UTF-8");
}
```

It sets the session cookie rules, opens the session, and adds the safe show helper `e()`.

### 4.2 requireLogin()

```php
function requireLogin() {
    if (!isset($_SESSION["LoggedInId"])) {
        header("Location: ../View/login.php");
        exit;
    }
    header("Cache-Control: no-store");
}
```

1. No `LoggedInId` in the session means not logged in.
2. Send the visitor to the login page and stop.
3. Otherwise, tell the browser not to keep a copy of this private page.

### 4.3 requireAdmin()

```php
function requireAdmin() {
    requireLogin();
    if (($_SESSION["Role"] ?? "") !== "admin") {
        http_response_code(403);
        die("Access denied.");
    }
}
```

1. First, you must be logged in.
2. Then your role must be `admin`.
3. `403` means **Forbidden**: we know you, but you may not.

### 4.4 The redirect loop trap

**Never** call `requireLogin()` on `View/login.php`. A visitor who is not logged in would be sent to login, which sends to login, again and again. The browser says **Too many redirects**.

## Part 5: CSRF and POST only

### 5.1 The attack

You are logged in as admin. You visit a bad website. It secretly makes your browser send a delete form to your site. Your browser may attach your session cookie. This is **CSRF** (Cross Site Request Forgery). **Forgery** means a fake.

The fix is a **token**: a secret random code that only your own pages know.

### 5.2 csrfToken()

```php
function csrfToken() {
    if (!isset($_SESSION["CsrfToken"])) {
        $_SESSION["CsrfToken"] = bin2hex(random_bytes(32));
    }
    return $_SESSION["CsrfToken"];
}
```

1. If there is no token yet, make one from 32 random bytes.
2. `bin2hex` turns it into readable text.
3. It is **cached** (kept and reused) in the session.

### 5.3 Put it in every POST form

```php
<input type="hidden" name="csrf" value="<?= e(csrfToken()) ?>">
```

### 5.4 checkCsrf() and postOnly()

```php
function checkCsrf() {
    $token = $_POST["csrf"] ?? "";
    if (!is_string($token) || !hash_equals(csrfToken(), $token)) {
        http_response_code(403);
        die("Invalid request.");
    }
}

function postOnly() {
    if ($_SERVER["REQUEST_METHOD"] !== "POST") {
        http_response_code(405);
        die("Method not allowed.");
    }
    checkCsrf();
}
```

1. Take the sent token.
2. `hash_equals` compares it safely with the real one.
3. Wrong or missing: `403`.
4. `postOnly` first refuses non POST requests with `405`, then checks the token.

These files call `postOnly()`: `validate.php`, `loginValidation.php`, `logout.php`, `update.php`, `delete.php`.

## Part 6: The full login flow

### 6.1 View/login.php

```php
<?php
require_once __DIR__ . "/../auth.php";

$error = $_SESSION["LoginError"] ?? "";
$message = $_SESSION["LoginMessage"] ?? "";
$username = $_SESSION["LoginUsername"] ?? ($_COOKIE["RememberedUsername"] ?? "");
unset($_SESSION["LoginError"], $_SESSION["LoginMessage"], $_SESSION["LoginUsername"]);

include __DIR__ . "/header.php";
?>
<p><?= e($message) ?></p>
<p class="error"><?= e($error) ?></p>
<form action="../Controller/loginValidation.php" method="post">
    <input type="hidden" name="csrf" value="<?= e(csrfToken()) ?>">
    <input type="text" name="username" value="<?= e($username) ?>">
    <input type="password" name="password">
    <input type="checkbox" name="remember"> Remember my username
    <button type="submit">Login</button>
</form>
<?php include __DIR__ . "/footer.php"; ?>
```

It reads the flash messages once, fills the username (from the last try, or the cookie), and shows the form.

### 6.2 Controller/loginValidation.php

```php
<?php
require_once __DIR__ . "/../auth.php";
require_once __DIR__ . "/../Model/Authentication.php";
postOnly();

$username = $_POST["username"] ?? "";
$username = is_string($username) ? trim($username) : "";
$password = $_POST["password"] ?? "";
$password = is_string($password) ? $password : "";

$account = authenticateStudent($username, $password);

if ($account === null) {
    $_SESSION["LoginError"] = "Wrong username or password.";
    $_SESSION["LoginUsername"] = $username;
    header("Location: ../View/login.php");
    exit;
}

session_regenerate_id(true);
$_SESSION["LoggedInId"] = $account["id"];
$_SESSION["LoggedInUsername"] = $account["username"];
$_SESSION["Role"] = $account["role"];

setcookie("RememberedUsername", $account["username"], [
    "expires"  => isset($_POST["remember"]) ? time() + 86400 * 7 : time() - 3600,
    "path"     => "/",
    "httponly" => true,
    "samesite" => "Lax"
]);

header("Location: ../View/dashboard.php");
exit;
```

1. Check POST and token.
2. Read and clean the input.
3. Ask the Model.
4. Failure: save messages and go back. Say "wrong username or password", not which one, so attackers learn less.
5. Success: new session ID (stops session fixation).
6. Save who you are.
7. Remember the username for 7 days, or delete the cookie.
8. Go to the dashboard (your main page).

### 6.3 Controller/logout.php

```php
<?php
require_once __DIR__ . "/../auth.php";
postOnly();

session_unset();
$p = session_get_cookie_params();
setcookie(session_name(), "", time() - 3600, $p["path"], $p["domain"], $p["secure"], $p["httponly"]);
session_destroy();

header("Location: ../View/login.php");
exit;
```

It removes the session data, expires the session cookie, destroys the session and goes to login.

## Part 7: Shared layout

**Layout** means the frame that pages share. **Navigation** means the menu of links.

### 7.1 View/header.php

```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Students</title>
    <link rel="stylesheet" href="../assets/style.css">
    <script src="../assets/validation.js" defer></script>
</head>
<body>
<nav>
<?php if (isset($_SESSION["LoggedInId"])): ?>
    <a href="dashboard.php">Dashboard</a>
    <form action="../Controller/logout.php" method="post">
        <input type="hidden" name="csrf" value="<?= e(csrfToken()) ?>">
        <button type="submit">Logout</button>
    </form>
<?php else: ?>
    <a href="login.php">Login</a>
    <a href="register.php">Register</a>
<?php endif; ?>
</nav>
<main>
```

Logged in people see Dashboard and Logout. Others see Login and Register. Logout is a **POST form**, not a link, so a bad website cannot easily log you out.

### 7.2 View/footer.php

```php
</main>
</body>
</html>
```

It closes what the header opened.

### 7.3 Order matters

1. Load `auth.php` (starts the session).
2. Run guards, redirects and cookies.
3. **Then** `include` the header.

The header prints HTML. After that, headers can no longer be sent.

## Quiz

1. What is the difference between authentication and authorization?
2. Why not store plaintext passwords?
3. Which function makes a hash?
4. Why do two hashes of the same password differ?
5. Which function checks a password?
6. Why use single quotes around a hash in code?
7. Where does SimpleLogin check the password?
8. Why does MVC login use session flash messages?
9. What does the database `authenticateStudent` return on success? On failure?
10. What does `requireLogin()` check?
11. What does `requireAdmin()` do for a student?
12. Why not guard `login.php` with `requireLogin()`?
13. What is CSRF?
14. Where is the CSRF token kept?
15. Which function compares tokens safely?
16. Status `403` and `405`: what do they mean?
17. Why call `session_regenerate_id(true)` after login?
18. Does `RememberedUsername` log you in?
19. Why is logout a POST form?
20. Why include the header after guards?
21. Write the hidden CSRF input.

## Answers

1. Who you are, and what you may do.
2. A stolen database would reveal every password.
3. `password_hash`
4. A random salt is used.
5. `password_verify`
6. So PHP does not treat `$` parts as variables.
7. In `login.php` itself.
8. Because it redirects, and variables are lost.
9. The account array. `null`.
10. That `LoggedInId` is in the session.
11. Sends `403` and "Access denied."
12. It causes an endless redirect.
13. Another website making your browser send a request.
14. In `$_SESSION["CsrfToken"]`.
15. `hash_equals`
16. Forbidden. Method Not Allowed.
17. To stop session fixation.
18. No.
19. So it needs the token and cannot be triggered by a simple link.
20. Headers cannot be sent after HTML.
21. `<input type="hidden" name="csrf" value="<?= e(csrfToken()) ?>">`
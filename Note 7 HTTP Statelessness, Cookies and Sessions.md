

Read Notes 2 to 6 first.

## Part 0: Words you need first

**HTTP**: the rules browsers and servers use to talk.

**Request** is what the browser asks. **Response** is what the server sends back.

**Header**: a hidden note that travels with a request or response.

**GET** is a request that asks for a page. **POST** is a request that sends form data.

**Login**: the website checks who you are and lets you in. **Logout**: you leave.

## Part 1: HTTP is stateless

**State** means what is remembered. **Stateless** means the server forgets you after each request.

```php
$count = 0;
$count = $count + 1;
echo $count;
```

Refresh the page a hundred times. It always shows `1`. PHP starts fresh each time, and all variables are thrown away when the response is sent.

But a website must remember things, such as "this person is logged in". Two tools help: **cookies** and **sessions**.

## Part 2: Cookie and session compared

A **cookie** is a small piece of text saved in **your browser**.

A **session** is data saved on the **server** for one visitor.

Where is it kept?

1. Cookie: in the browser.
2. Session: in a file on the server.

Which PHP array?

1. Cookie: `$_COOKIE`
2. Session: `$_SESSION`

What can it hold?

1. Cookie: text only.
2. Session: text, numbers, `true` or `false`, arrays and more.

How long does it live?

1. Cookie: until the expiry time you set. With no time set, until the browser closes.
2. Session: normally until the browser closes, you log out, or the server clears old unused data.

Can the user edit it?

1. Cookie: **yes**.
2. Session: not directly. The user only holds the ID.

Good for?

1. Cookie: theme color, remembered username.
2. Session: login, cart, messages.

## Part 3: Cookies

### 3.1 The golden rule

Call `setcookie()` **before** any HTML or `echo`. A cookie travels in a header, and headers must go first. Even one empty line before `<?php` breaks it, with the message `Headers already sent`.

### 3.2 The parameters

A **parameter** is a value you give to a function.

```php
setcookie("name", "value", time() + 3600, "/", "", false, true);
```

In order:

1. **name**: what the cookie is called.
2. **value**: the text inside.
3. **expire**: when it dies. `time()` is the number of seconds since 1 January 1970. So `time() + 3600` is one hour from now.
4. **path**: which part of the site gets it. `"/"` means the whole site.
5. **domain**: which website address gets it. `""` means the current one. A **domain** is the site name, such as `example.com`.
6. **secure**: `true` means send only over **HTTPS** (the locked form of HTTP).
7. **httponly**: `true` means JavaScript cannot read it. This helps if an attacker sneaks a script into your page.

### 3.3 The newer way (PHP 7.3 and later)

```php
setcookie("Theme", "dark", [
    "expires"  => time() + 86400 * 7,
    "path"     => "/",
    "secure"   => false,
    "httponly" => true,
    "samesite" => "Lax"
]);
```

1. The settings sit in an associative array (a list with named keys).
2. `86400` is the seconds in one day, so `86400 * 7` is seven days.
3. `samesite => "Lax"` tells the browser: do not send this cookie with most requests that start from **other** websites, such as a hidden form. Clicking a normal link to your site still sends it.
4. `secure` is `false` here because local XAMPP uses plain HTTP.

### 3.4 Create, read, update, delete

**Create**

```php
setcookie("RememberedUsername", "rahim", time() + 86400 * 7, "/");
```

**Read**, on the **next** request

```php
$username = $_COOKIE["RememberedUsername"] ?? "";
```

`$_COOKIE` is filled from what the browser **sent**. Right after `setcookie()`, in the same run, it is not there yet. Reload once.

**Update**: set it again with the same name, path and domain.

```php
setcookie("RememberedUsername", "karim", time() + 86400 * 7, "/");
```

**Delete**: there is no delete function. Set an expiry in the **past**, with the same name and path.

```php
setcookie("RememberedUsername", "", time() - 3600, "/");
```

### 3.5 Are cookies turned on?

A user can switch cookies off. To test, set one, reload, and see if it came back. File `cookietest.php`:

```php
<?php
if (isset($_GET["check"])) {
    echo isset($_COOKIE["TestCookie"]) ? "Cookies are on." : "Cookies are off.";
} else {
    setcookie("TestCookie", "1", time() + 3600, "/");
    header("Location: cookietest.php?check=1");
    exit;
}
```

1. First visit: no `check` in the URL (the web address). So we set the cookie and redirect (send the browser to a new address).
2. Second visit: `check` is there. We look for the cookie.
3. `? :` means: if true show the first text, else the second.

### 3.6 Cookies are not safe for secrets

Press `F12` to open **DevTools** (browser tools for developers). In the **Application** or **Storage** tab you can see, change and delete cookies.

So **never** keep these in a cookie and believe them: "is logged in", the user's **role** (such as admin or student), or prices. Never keep a password in one.

### 3.7 Course use 1: RememberedUsername

It lasts 7 days and is HttpOnly. It only **fills in the username box**. It does **not** log the user in.

```php
setcookie("RememberedUsername", $username, [
    "expires"  => time() + 86400 * 7,
    "path"     => "/",
    "httponly" => true,
    "samesite" => "Lax"
]);
```

### 3.8 Course use 2: Light and dark theme

A **theme** is a color style. File `theme.php`:

```php
<?php
$theme = $_COOKIE["Theme"] ?? "light";

if (isset($_GET["theme"])) {
    $theme = $_GET["theme"];
    setcookie("Theme", $theme === "dark" ? "dark" : "light", time() + 86400 * 7, "/");
}

if ($theme !== "dark") {
    $theme = "light";
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Theme</title>
</head>
<body style="<?= $theme === "dark" ? "background: black; color: white;" : "" ?>">
    <a href="theme.php?theme=light">Light</a>
    <a href="theme.php?theme=dark">Dark</a>
</body>
</html>
```

1. Read the saved theme, or use light.
2. If a link was clicked, take the new choice and save it.
3. Allow only `dark` or `light`, because a user can type anything.
4. `style` changes the look of the page.

## Part 4: Sessions

### 4.1 How a session works

1. You visit. The server makes a random **session ID** (a long code).
2. The server makes a file named `sess_` plus that ID. The folder is told by `session_save_path()`, for example `C:\xampp\tmp`.
3. The browser saves only the ID, in a cookie named `PHPSESSID` (or your own name).
4. Next time, the browser sends the ID. The server opens the matching file.

It is like a cloakroom: you keep a small ticket, and they keep your bag.

Anyone who steals the ID can pretend to be you, so protect it.

### 4.2 Settings before starting

```php
session_name("StudentSession");
session_set_cookie_params([
    "path"     => "/",
    "httponly" => true,
    "samesite" => "Lax"
]);
session_start();
```

1. `session_name` changes the cookie's name.
2. `session_set_cookie_params` sets the rules for that cookie.
3. `session_start` opens the session.

The first two must come **before** `session_start`.

### 4.3 session_start

Call it **before** reading or writing `$_SESSION`, and before any HTML.

Every file that uses the session must call it. If your site uses a custom name, every file must set that same name first. That is why such lines often live in `auth.php`, a shared file.

The short examples below use just `session_start();`.

### 4.4 Create, update, remove

```php
session_start();

$_SESSION["user"] = "Rahim";    // create
$_SESSION["user"] = "Karim";    // update
unset($_SESSION["user"]);       // remove one entry
session_unset();                // remove all entries
session_destroy();              // delete the session data on the server
```

An **entry** is one key with its value.

### 4.5 Session fixation

**Session fixation** is an attack: the attacker gets you to use a session ID that he already knows. After you log in, he uses the same ID and is in your account.

The fix, right after a correct login:

```php
session_regenerate_id(true);
```

**Regenerate** means make a new one. `true` means delete the old one.

### 4.6 Complete logout

```php
<?php
session_start();
session_unset();

$p = session_get_cookie_params();
setcookie(session_name(), "", time() - 3600, $p["path"], $p["domain"], $p["secure"], $p["httponly"]);

session_destroy();
header("Location: login.php");
exit;
```

1. Start the session, so PHP knows which one.
2. Remove all entries.
3. `session_get_cookie_params()` gives the settings of the session cookie.
4. Expire that cookie with a past time. `session_name()` with nothing inside gives the cookie's name.
5. Destroy the server data.
6. Redirect and stop.

In your course, logout is sent by POST with a secret token (Note 8).

### 4.7 Stop private pages being cached

**Cache** means a saved copy that the browser keeps to load faster. After logout, the **Back** button may show the old private page.

```php
header("Cache-Control: no-store");
```

This says: do not keep a copy. Put it on private pages, before any output (anything shown).

## Part 5: Session patterns and lab tasks

### 5.1 Flash messages

A message shown **once** after a redirect.

In the handling file:

```php
<?php
session_start();
$_SESSION["LoginError"] = "Wrong username or password.";
header("Location: login.php");
exit;
```

In the page:

```php
<?php
session_start();
$error = $_SESSION["LoginError"] ?? "";
unset($_SESSION["LoginError"]);
?>
<p><?= htmlspecialchars($error) ?></p>
```

1. Read it into a normal variable.
2. Remove it, so it does not show again.
3. `htmlspecialchars` makes text safe to show.

Your course also uses `LoginUsername` (to refill the box), `LoginMessage` and `DashboardMessage` the same way.

### 5.2 Page visit counter with reset

File `counter.php`:

```php
<?php
session_start();

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    unset($_SESSION["PageVisits"]);
    header("Location: counter.php");
    exit;
}

$_SESSION["PageVisits"] = ($_SESSION["PageVisits"] ?? 0) + 1;
?>
<p>Visits: <?= $_SESSION["PageVisits"] ?></p>
<form method="post">
    <button type="submit">Reset</button>
</form>
```

1. `$_SERVER["REQUEST_METHOD"]` tells if it is GET or POST.
2. POST means Reset was pressed: remove the count and redirect.
3. Otherwise take the old count (or 0) and add 1.

Compare with Part 1: now the number really goes up.

### 5.3 Multi page form

The form is split into three pages. A **guard** (a check at the start of a page) stops people skipping steps.

File `step1.php`:

```php
<?php
session_start();

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $name = $_POST["name"] ?? "";
    if (is_string($name) && trim($name) !== "") {
        $_SESSION["name"] = trim($name);
        header("Location: step2.php");
        exit;
    }
}
?>
<form method="post">
    Name: <input type="text" name="name">
    <button type="submit">Next</button>
</form>
```

File `step2.php`:

```php
<?php
session_start();

if (!isset($_SESSION["name"])) {
    header("Location: step1.php");
    exit;
}

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $city = $_POST["city"] ?? "";
    if (is_string($city) && trim($city) !== "") {
        $_SESSION["city"] = trim($city);
        header("Location: step3.php");
        exit;
    }
}
?>
<form method="post">
    City: <input type="text" name="city">
    <button type="submit">Next</button>
</form>
```

File `step3.php`:

```php
<?php
session_start();

if (!isset($_SESSION["name"], $_SESSION["city"])) {
    header("Location: step1.php");
    exit;
}
?>
<p>Name: <?= htmlspecialchars($_SESSION["name"]) ?></p>
<p>City: <?= htmlspecialchars($_SESSION["city"]) ?></p>
```

1. Each step checks the input and saves it in the session.
2. Step 2 needs the name. Step 3 needs both.
3. `isset` with two things is true only if both exist.

### 5.4 Shopping cart

A **cart** is a shopping basket. File `cart.php`:

```php
<?php
session_start();

$products = ["pen" => 10, "book" => 200];   // prices stay on the server

if (!isset($_SESSION["Cart"])) {
    $_SESSION["Cart"] = [];
}

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    if (isset($_POST["add"])) {
        $item = $_POST["add"];
        if (is_string($item) && isset($products[$item])) {
            $_SESSION["Cart"][] = $item;
        }
    } elseif (isset($_POST["remove"])) {
        $index = filter_var($_POST["remove"], FILTER_VALIDATE_INT);
        if ($index !== false) {
            unset($_SESSION["Cart"][$index]);
        }
    }
    header("Location: cart.php");
    exit;
}
?>
<form method="post">
    <button type="submit" name="add" value="pen">Add pen</button>
    <button type="submit" name="add" value="book">Add book</button>
</form>

<?php foreach ($_SESSION["Cart"] as $index => $item): ?>
    <form method="post">
        <?= htmlspecialchars($item) ?>: <?= $products[$item] ?> taka
        <button type="submit" name="remove" value="<?= $index ?>">Remove</button>
    </form>
<?php endforeach; ?>
```

1. `$products` is the list of items and prices.
2. If there is no cart yet, make an empty one.
3. **Add**: accept only items that exist in `$products`, then put it at the end of the cart.
4. **Remove**: get the position number. `filter_var` with `FILTER_VALIDATE_INT` checks that it is a whole number. `unset` removes that item.
5. Redirect after POST, so Refresh does not add again.
6. `as $index => $item` gives both the key and the value in each round.
7. `foreach (...):` with `endforeach;` is another way to write a loop inside HTML.
8. The price comes from the server list, never from the browser.

A real site would also add the secret token from Note 8 to these forms.

## Part 6: How this links to other notes

1. `RememberedUsername` fills the login box (Note 8).
2. `session_regenerate_id(true)` and logout are the heart of login (Note 8).
3. `requireLogin()` in `auth.php` uses `no-store` (Note 8).

## Quiz

1. What does stateless mean?
2. Where is a cookie stored? Where is session data stored?
3. Which one can the user edit directly?
4. Why must `setcookie()` come before HTML?
5. What does `time() + 3600` mean?
6. How many days is `86400 * 7` seconds?
7. You set a cookie. Can you read it from `$_COOKIE` in the same run?
8. How do you delete a cookie?
9. What does `httponly` do?
10. Does `RememberedUsername` log you in?
11. What does the browser keep for a session?
12. What must you call before using `$_SESSION`?
13. What is the difference between `unset($_SESSION["a"])` and `session_unset()`?
14. What does `session_destroy()` do?
15. Why use `session_regenerate_id(true)` on login?
16. What does `Cache-Control: no-store` do?
17. What is a flash message?
18. Why does `step3.php` have a guard?
19. Why are prices kept on the server?
20. List the steps of a complete logout.
21. Write the line that adds `"pen"` to `$_SESSION["Cart"]`.

## Answers

1. The server forgets after each request.
2. Cookie in the browser. Session data on the server.
3. The cookie.
4. Cookies travel in headers, which must be sent first.
5. One hour from now.
6. Seven.
7. No. On the next request.
8. Set it again with a past expiry, same name and path.
9. Stops JavaScript reading the cookie.
10. No. It only fills the box.
11. Only the session ID.
12. `session_start()`
13. The first removes one entry. The second removes all.
14. Deletes the session data on the server.
15. To stop session fixation.
16. Tells the browser not to keep a copy of the page.
17. A message shown once, then removed.
18. So people cannot skip the earlier steps.
19. The user can change anything in the browser.
20. Start session, unset all, expire cookie, destroy, redirect.
21. `$_SESSION["Cart"][] = "pen";`


Read Notes 2 to 9 first.

## Part 0: Words you need first

**Server**: the computer or program that runs PHP. **Browser** (or **client**): your side.

**Request** is what the browser asks. **Response** is what comes back.

**AJAX**: JavaScript asking the server for data **without reloading the page**. (The name means Asynchronous JavaScript and XML. Today JSON is usually used instead of XML.)

**Asynchronous**: the code does not stop and wait. It carries on, and handles the answer when it arrives. Like ordering tea and chatting until it comes.

**JSON**: a simple text format for data, such as `{"exists":true}`.

**Endpoint**: one address that a program can call. An **API** is a set of endpoints for programs to use.

**Dynamic**: made fresh each time, depending on the request.

## Part 1: PHP JSON endpoints

A normal PHP page sends HTML. An endpoint sends **only data**.

```php
<?php
header("Content-Type: application/json; charset=UTF-8");
header("Cache-Control: no-store");

http_response_code(200);
echo json_encode(["exists" => false]);
```

1. `Content-Type` tells the browser "this is JSON".
2. `no-store` says do not keep a copy, because the answer can change.
3. `http_response_code` sets the status number.
4. `json_encode` turns a PHP array into JSON text.

Status codes:

1. `200`: OK.
2. `400`: Bad Request (you sent wrong data).
3. `403`: Forbidden (not allowed).
4. `500`: Server Error.

Do not print any HTML or extra text, or the JSON breaks.

## Part 2: Controller/check_id.php

It answers: "Is this student ID or username already taken?"

Address example: `check_id.php?field=username&value=rahim`

```php
<?php
require_once __DIR__ . "/../Model/Student.php";

header("Content-Type: application/json; charset=UTF-8");
header("Cache-Control: no-store");

$field = $_GET["field"] ?? "";
$value = $_GET["value"] ?? "";

if (!is_string($value) || trim($value) === "" || strlen($value) > 50
    || !in_array($field, ["id", "username"], true)) {
    http_response_code(400);
    echo json_encode(["error" => "Invalid request"]);
    exit;
}

$value = trim($value);
$exists = $field === "id" ? studentIdExists($value) : usernameExists($value);

echo json_encode(["exists" => $exists]);
```

Step by step:

1. Load the Model, which has the check functions.
2. Read `field` and `value` from the URL (`$_GET`).
3. Refuse empty, too long, or unknown field with `400`. `in_array` with `true` is a strict list check.
4. Pick the right function with `? :` (if this, then that, else other).
5. Send `{"exists":true}` or `{"exists":false}`.

This is only an **early hint** for the user. When the form is sent, PHP still checks again, and the database `UNIQUE` rule is the final guard.

## Part 3: Controller/search.php

Live search results, for admins only.

```php
<?php
require_once __DIR__ . "/../auth.php";
require_once __DIR__ . "/../Model/Student.php";

header("Content-Type: application/json; charset=UTF-8");
header("Cache-Control: no-store");

if (!isset($_SESSION["LoggedInId"]) || ($_SESSION["Role"] ?? "") !== "admin") {
    http_response_code(403);
    echo json_encode(["error" => "Access denied"]);
    exit;
}

$search = $_GET["search"] ?? "";
$search = is_string($search) ? trim($search) : "";

$result = getStudents($search);
$students = [];

while ($row = $result->fetch_assoc()) {
    $students[] = [
        "id"        => $row["id"],
        "name"      => $row["name"],
        "id_number" => $row["id_number"]
    ];
}

echo json_encode($students);
```

1. Check admin. We do not use `requireAdmin()` here, because it redirects or prints plain text, and JavaScript expects JSON.
2. Get the search text.
3. Ask the Model.
4. Build an array with only three things. Never send the password hash.
5. Send it as JSON, such as `[{"id":2,"name":"Rahim","id_number":"101"}]`.

## Part 4: JavaScript AJAX (assets/validation.js)

### 4.1 New words

1. **Callback**: a function you give to another function, to be run later.
2. **Event**: something that happens, such as typing or clicking.
3. **Listener**: code that waits for an event.
4. The `input` event: the text in a box changed.
5. The `blur` event: you left the box.
6. **Parse**: read text and turn it into data.

### 4.2 requestJSON

```js
function requestJSON(url, onSuccess, onError) {
    const xhr = new XMLHttpRequest();
    xhr.open("GET", url, true);

    xhr.onload = function () {
        if (xhr.status === 200) {
            try {
                const data = JSON.parse(xhr.responseText);
                onSuccess(data);
            } catch (error) {
                onError();
            }
        } else {
            onError();
        }
    };

    xhr.onerror = function () {
        onError();
    };

    xhr.send();
}
```

Line by line:

1. It takes an address and two callbacks: one for good, one for bad.
2. `XMLHttpRequest` is the browser tool for AJAX. `new` makes one.
3. `open("GET", url, true)` prepares the request. `true` means asynchronous.
4. `onload` runs when an answer arrives.
5. `status === 200` means OK.
6. `JSON.parse` turns text into a JavaScript value.
7. `try` and `catch`: try this, and if it fails, run the `catch` part instead of crashing.
8. `onerror` runs if the network fails. A **network** is the link between computers.
9. `send` actually sends it.

### 4.3 encodeURIComponent

```js
"check_id.php?value=" + encodeURIComponent("a&b c")
```

It becomes `value=a%26b%20c`. Signs like `&` and spaces have special meaning in a URL, so they are changed into safe codes.

### 4.4 checkAvailability

**Availability** means "is it free to use?"

```js
function checkAvailability(inputId, messageId, field) {
    const input = document.getElementById(inputId);
    const message = document.getElementById(messageId);

    if (!input || !message) {
        return;
    }

    input.addEventListener("input", function () {
        message.textContent = "";
    });

    input.addEventListener("blur", function () {
        const value = input.value.trim();
        if (value === "") {
            return;
        }

        requestJSON(
            "../Controller/check_id.php?field=" + field + "&value=" + encodeURIComponent(value),
            function (data) {
                message.textContent = data.exists ? "Already taken." : "Available.";
            },
            function () {
                message.textContent = "Could not check now.";
            }
        );
    });
}

checkAvailability("studentID", "idMessage", "id");
checkAvailability("username", "usernameMessage", "username");
```

1. Find the box and the message place.
2. If the page does not have them, stop. The same script loads on many pages.
3. While you type (`input`), clear the old message.
4. When you leave the box (`blur`), ask the server.
5. Show the answer with `textContent`.

In the HTML:

```html
<input type="text" id="studentID" name="StudentID">
<span id="idMessage"></span>

<input type="text" id="username" name="StudentUsername">
<span id="usernameMessage"></span>
```

## Part 5: Live search

**Live search**: results change as you type.

HTML:

```html
<input type="text" id="LiveSearch">
<div id="results"></div>
```

A `div` is a plain container box. (The id `results` is an example name.)

JavaScript:

```js
const searchBox = document.getElementById("LiveSearch");

if (searchBox) {
    const results = document.getElementById("results");
    let timer;
    let requestNumber = 0;

    searchBox.addEventListener("input", function () {
        clearTimeout(timer);
        const current = ++requestNumber;

        timer = setTimeout(function () {
            const url = "../Controller/search.php?search=" + encodeURIComponent(searchBox.value.trim());

            requestJSON(url, function (students) {
                if (current !== requestNumber) {
                    return;
                }
                results.textContent = "";

                students.forEach(function (student) {
                    const p = document.createElement("p");
                    const link = document.createElement("a");

                    link.textContent = student.name + " (" + student.id_number + ")";
                    link.href = "../View/update.php?id=" + encodeURIComponent(student.id);

                    p.appendChild(link);
                    results.appendChild(p);
                });
            }, function () {
                if (current === requestNumber) {
                    results.textContent = "Search failed.";
                }
            });
        }, 250);
    });
}
```

### 5.1 Debouncing

**Debounce** means: wait until the typing pauses before sending.

1. `setTimeout(f, 250)` runs `f` after 250 milliseconds. A **millisecond** is one thousandth of a second.
2. `clearTimeout(timer)` cancels the waiting one.
3. Each new letter cancels the old wait and starts again. So typing "rahim" quickly sends one request, not five.

### 5.2 Race condition guard

A **race condition** is when results depend on which thing finishes first. The answer for "ra" may arrive **after** the answer for "rahim" and replace it.

1. Every keystroke raises `requestNumber` by 1. `++` means add one, then use the new value.
2. Each request remembers its own number in `current`.
3. When the answer comes, if the numbers differ, it is old, so `return` ignores it.

### 5.3 Safe page building

1. `createElement("p")` makes a new paragraph. `createElement("a")` makes a new link.
2. `textContent` puts in plain text.
3. `appendChild` puts one element inside another.
4. `forEach` runs a function for every item in the list.

`innerHTML` is another way to fill the page, but it reads text as HTML. A name containing code could then run (the XSS attack from Note 3). `textContent` never does that.

## Part 6: The whole journey

1. You type in the box.
2. JavaScript waits 250 ms, then sends a GET request.
3. PHP checks admin, asks the Model, sends JSON.
4. JavaScript parses it and builds the links.
5. The page never reloads.

To see it, press `F12`, open the **Network** tab, and click a request to view its status and JSON.

## Quiz

1. What is AJAX?
2. What does asynchronous mean?
3. Which header says the response is JSON?
4. What does `json_encode` do?
5. Match: `200`, `400`, `403`, `500`.
6. Which two values may `field` have in `check_id.php`?
7. What JSON comes back if the username is taken?
8. Is the AJAX check enough for safety?
9. Who may use `search.php`?
10. What is a callback?
11. What does `JSON.parse` do?
12. Why use `try` and `catch`?
13. Why `encodeURIComponent`?
14. What is the difference between `input` and `blur`?
15. What is debouncing?
16. What problem does `requestNumber` solve?
17. Why `textContent` and not `innerHTML`?
18. When does `onerror` run?
19. Write the JSON header line.
20. Write a line that waits 500 milliseconds and then runs `search`.

## Answers

1. JavaScript getting data without reloading the page.
2. The code does not wait; it handles the answer later.
3. `Content-Type: application/json`
4. Turns PHP data into JSON text.
5. OK, Bad Request, Forbidden, Server Error.
6. `id` and `username`
7. `{"exists":true}`
8. No. PHP and the database check again.
9. A logged in admin.
10. A function given to another to run later.
11. Turns JSON text into data.
12. So bad JSON does not crash the code.
13. To make text safe inside a URL.
14. `input`: the text changed. `blur`: you left the box.
15. Waiting for typing to pause.
16. Old answers replacing newer ones.
17. It never runs code.
18. When the network fails.
19. `header("Content-Type: application/json; charset=UTF-8");`
20. `setTimeout(search, 500);`
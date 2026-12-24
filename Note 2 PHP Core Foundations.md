

This note assumes you know nothing. Read from top to bottom. Do not skip, because each part uses words from the parts before it.

One promise about symbols: you will see the `-` sign only inside code, where the computer needs it.

## Part 0: Words you need first

**Computer program**: a list of orders that a computer follows.

**Code**: the text of those orders, written by a person.

**File**: a named box on a computer that holds text or other things. `home.php` is a file.

**Browser**: the app you use to open websites, such as Chrome.

**Server**: a computer (or a program on a computer) that waits for someone to ask for a page, and then sends it back. Your XAMPP setup makes your own computer act as a server.

**Request**: the browser asking the server for something.

**Response**: what the server sends back.

**HTML**: the language that describes what a web page shows. It uses **tags**, which are words inside `< >`. For example `<b>Hello</b>` shows the word Hello in **bold** (thick letters). `<b>` opens and `</b>` closes.

**PHP**: a programming language that runs on the server. It builds the page before the browser gets it.

So the story is:

1. Browser sends a request.
2. Server runs the PHP code.
3. PHP makes HTML.
4. Server sends the HTML as the response.
5. Browser shows it.

The browser never sees your PHP code. It only sees the result.

**Run** or **execute**: when the computer actually follows the orders.

## Part 1: Syntax and output

**Syntax** means the grammar rules of a language. If you break them, the code does not run.

**Output** means what the code sends out, usually onto the page.

### 1.1 PHP tags

```php
<?php
echo "Hello";
?>
```

Line by line:

1. `<?php` means "PHP code starts here".
2. `echo "Hello";` means "send the word Hello to the page".
3. `?>` means "PHP code stops here".

`;` is the **semicolon**. It ends one order, like a full stop ends a sentence. A **statement** is one full order. Forget the `;` and you usually get an error. An **error** is a message saying something is wrong.

If a file holds **only** PHP (no HTML at all), we leave out the closing `?>`. Why? Any empty line after `?>` gets sent to the page by accident, and that can break things later.

### 1.2 echo and HTML

`echo` sends text to the page. The text can contain HTML tags.

```php
<?php
echo "<h1>My Page</h1>";
echo "<p>Welcome</p>";
```

`<h1>` means a big heading. `<p>` means a paragraph (a block of text). The browser reads these tags and shows a big title and then a line of text.

### 1.3 Short echo tag

```php
<p><?= $value ?></p>
```

`<?=` is a short way to write `<?php echo`. We use it when we are inside HTML and only want to print one thing. (`$value` is a variable. You learn it in Part 2.)

**Print** here means "show on the page".

### 1.4 Comments

```php
// This line is a note for humans. PHP skips it.
echo "Hi"; // A note can also sit after code.
```

A **comment** is text the computer ignores.

### 1.5 Joining text with a dot

A **string** is a piece of text inside quote marks. **Quote marks** are `"` or `'`.

**Concatenation** means gluing strings together. In PHP the glue is the dot `.`

```php
echo "Hello " . "Rahim" . "!";
```

Output: `Hello Rahim!`

Notice the space inside `"Hello "`. PHP does not add spaces for you.

## Part 2: Variables and data types

### 2.1 Variables

A **variable** is a box with a name. You put a value in it and use it later. A **value** is the thing inside.

```php
$name = "Rahim";
echo $name;
```

1. `$name = "Rahim";` puts the text Rahim into a box called `name`.
2. `echo $name;` shows what is in the box.

Rules for names:

1. A name starts with `$`.
2. After `$` comes a letter or `_` (underscore). It cannot start with a number.
3. Names are **case sensitive**. This means big and small letters are different. `$name` and `$Name` are two different boxes.

The style `$studentName` (each new word starts with a big letter) is easy to read.

A **data type** means the kind of value in the box.

### 2.2 Strings

```php
$a = "Rahim";   // double quotes
$b = 'Karim';   // single quotes
$c = "";        // empty string: text with nothing in it
```

One difference:

```php
$name = "Rahim";
echo "Hi $name";   // shows: Hi Rahim
echo 'Hi $name';   // shows: Hi $name
```

Double quotes look inside for variables. Single quotes show the text exactly as typed.

### 2.3 Integers

An **integer** is a whole number with no point: `0`, `1`, `25`.

```php
$age = 20;
```

Text that looks like a number is still text: `"20"` is a string, `20` is an integer.

**Type casting** means forcing a value to become another type.

```php
$text = "25";
$number = (int) $text;   // now it is the integer 25
```

`(int)` means "make this an integer". Careful: `(int) "abc"` becomes `0`.

### 2.4 Booleans

A **boolean** has only two possible values: `true` (yes) or `false` (no).

```php
$isLoggedIn = false;
```

"Logged in" means the website has checked who you are and let you in.

### 2.5 null

`null` means "there is no value here".

```php
$photo = null;
```

`null`, `""` and `0` are three different things. `""` is an empty text. `0` is a number. `null` is nothing at all.

### 2.6 Arrays

An **array** is one box that holds many values. Each value sits at a place, and each place has a label called a **key**. One value in an array is called an **item** or **element**.

#### Indexed array

Keys are numbers, and they **start at 0**.

```php
$genders = ["male", "female", "other"];
echo $genders[0];   // male
echo $genders[2];   // other
```

`[ ]` are called **square brackets**.

#### Associative array

You choose the keys yourself, as words. `=>` means "this key holds this value".

```php
$row = [
    "name" => "Rahim",
    "id"   => "22 101"
];
echo $row["name"];   // Rahim
```

You can also add a key later:

```php
$errors = [];                               // empty array
$errors["StudentName"] = "Name is needed."; // key StudentName now exists
```

#### Appending

**Append** means add to the end. Use empty brackets `[]`.

```php
$students = [];
$students[] = "Rahim";   // goes to key 0
$students[] = "Karim";   // goes to key 1
```

You can append a whole array inside an array:

```php
$students[] = ["name" => "Sumi", "id" => "103"];
```

Your course also writes this:

```php
$_SESSION["Cart"][] = "Pen";
```

A **session** is a memory box that the server keeps for one visitor. A **cart** is a shopping basket. So this line means "add Pen to this visitor's basket". You learn sessions fully in Note 7. For now only notice the `[]`.

## Part 3: Operators and control flow

An **operator** is a symbol that does a job, like `+`.

### 3.1 Assignment `=`

```php
$x = 5;
```

`=` means "put the right side into the left box". It does **not** ask "are they equal?".

### 3.2 Comparing

To **compare** means to ask a question about two values. The answer is always `true` or `false`.

```php
5 == "5"    // true:  loose. PHP changes types and compares.
5 === "5"   // false: strict. Value AND type must be the same.
5 !== "5"   // true:  strict "not the same"
```

**Loose** means relaxed. **Strict** means careful. Your course uses strict `===` and `!==` because they do not surprise you.

### 3.3 Bigger and smaller

```php
$age < 18     // smaller than 18
$age <= 18    // smaller than or equal to 18
$age > 18     // bigger than 18
$age >= 18    // bigger than or equal to 18
```

These are called **relational** comparisons.

### 3.4 Logical operators

**Logic** here means joining yes and no questions.

```php
!$isLoggedIn              // NOT: turns true into false, false into true
$age >= 18 && $hasId      // AND: both must be true
$isAdmin || $isOwner      // OR: at least one must be true
```

**Admin** (administrator) means the boss user of a website, who can do more than others.

### 3.5 Null coalescing `??`

The long name only means: "if the left thing is missing or null, use the right thing".

```php
$row = ["name" => "Rahim"];
echo $row["name"] ?? "Unknown";    // Rahim
echo $row["email"] ?? "No email";  // No email
```

Without `??`, asking for the missing key `email` gives a warning. A **warning** is a message about a problem that does not stop the program.

A **default** is the value used when nothing else is given.

`??` only steps in for missing or `null`. An empty string `""` is kept.

### 3.6 Ternary operator

A short way to choose between two values.

```php
$message = $age >= 18 ? "Adult" : "Child";
```

Read it as: question `?` answer if yes `:` answer if no.

### 3.7 if, elseif, else

**Control flow** means the order in which lines run. A **condition** is a yes or no question.

```php
$marks = 65;

if ($marks >= 80) {
    echo "A";
} elseif ($marks >= 60) {
    echo "B";
} else {
    echo "C";
}
```

1. PHP asks: is 65 at least 80? No.
2. It asks: is 65 at least 60? Yes. It shows `B`.
3. `else` is skipped.

`{ }` are **curly braces**. They hold a group of lines. That group is called a **block**.

### 3.8 Loops

A **loop** repeats lines.

#### foreach

"For each item in this array, do this."

```php
$genders = ["male", "female", "other"];

foreach ($genders as $item) {
    echo $item . "<br>";
}
```

Round 1: `$item` is male. Round 2: female. Round 3: other. Then it stops. `<br>` is the HTML tag for a new line.

Your course uses it to show all errors, all **radio options** (choice circles where you pick one, Note 3), and all cart items.

#### while

"Keep going while the answer is yes."

First, two words. A **database** is an organized store of data on a computer. **Data** means pieces of information. A database has **tables**, and each line in a table is a **row**. **MySQL** is the database program you use.

```php
while ($row = $result->fetch_assoc()) {
    echo $row["name"];
}
```

1. `$result` holds the rows that came back from the database.
2. `->` means "use something that belongs to this thing".
3. `fetch_assoc()` means "give me the next row as an associative array". **Fetch** means go and get.
4. The row is put into `$row`.
5. When no rows are left it gives `null`, which counts as no, so the loop stops.

## Part 4: Functions, scope and stopping

### 4.1 Functions

A **function** is a named group of lines that you write once and use many times.

```php
function greet($name) {
    return "Hello " . $name;
}

echo greet("Rahim");
```

1. `function greet($name)` makes a function called `greet`.
2. `$name` is a **parameter**: an empty box waiting for a value.
3. `return` hands an answer back.
4. `greet("Rahim")` is **calling** the function, which means using it. `"Rahim"` is the **argument**, the value you put into the box.

### 4.2 return and echo are different

`echo` shows something on the page.

`return` gives a value back to the code that called the function. Nothing appears on the page.

```php
function add($a, $b) {
    return $a + $b;
}
$total = add(2, 3);   // $total is 5. Nothing shown yet.
echo $total;          // now 5 is shown
```

Also, `return` ends the function at once.

### 4.3 Scope and global

**Scope** means where a variable can be seen. A variable made outside a function cannot be seen inside it.

```php
$conn = "my database connection";

function test() {
    global $conn;   // "use the outside $conn"
    echo $conn;
}
test();
```

A **connection** is the open line between PHP and the database. Your course names it `$conn`. Every function that talks to the database starts with `global $conn;`.

A **Model** file is a file that holds the functions for working with data. Your course has `Model/Student.php` and `Model/Authentication.php`. (**Authentication** means checking who someone is.) In `Model/Student.php`, `Model/` is a **folder**, which is a box that holds files.

### 4.4 Stopping the code

```php
exit;                    // stop now
die("Access denied.");   // show this message, then stop
```

A **script** is one PHP file being run. After `exit` or `die`, no more lines run.

## Part 5: Ready made functions

PHP already has many functions. These are called **built in** functions.

### 5.1 Text and type

```php
trim("  Rahim  ")     // "Rahim": removes spaces from both ends
strlen("Rahim")       // 5: the length
is_string("hi")       // true: is it text?
strpos("hello", "l")  // 2: position of the first "l", counting from 0
ucfirst("rahim")      // "Rahim": makes the first letter big
```

Two traps:

1. `strlen` counts **bytes**, not letters. A **byte** is a small unit of computer storage. An English letter takes 1 byte. A Bangla letter takes 3.
2. `strpos` gives `false` if not found. But position `0` also looks like no. So always write `strpos($text, "a") !== false`.

### 5.2 Checking arrays and variables

```php
isset($x)     // true if $x exists and is not null
empty($x)     // true if $x is missing or "empty": "", 0, "0", null, false, []
unset($x)     // removes $x
in_array("male", ["male", "female"], true)   // true: is this value in the list?
```

The last `true` in `in_array` means "be strict", like `===`.

Trap: `empty("0")` is `true`, even though someone may really have typed 0.

### 5.3 htmlspecialchars and the helper e()

Problem: what if a user types HTML or code as their name? The browser would run it as real code.

**Escaping** means changing special symbols into harmless ones, so they show as plain text.

```php
function e($value) {
    return htmlspecialchars((string) $value, ENT_QUOTES, "UTF-8");
}

echo e("<b>Hi</b>");
```

The page shows the letters `<b>Hi</b>`, not a bold Hi.

Piece by piece:

1. `(string) $value` turns the value into text.
2. `ENT_QUOTES` means "also make both kinds of quote marks safe".
3. `"UTF-8"` is the **character encoding**: the rule for storing letters of many languages as bytes.

A **helper** is a small function you write to save typing. `e` is your helper.

### 5.4 Random and safe functions

**Random** means nobody can guess it.

```php
$bytes = random_bytes(16);   // 16 random bytes (not readable)
$name  = bin2hex($bytes);    // 32 readable characters
```

**Hex** is a way of writing numbers using `0` to `9` and `a` to `f`. `bin2hex` means "raw bytes to hex". A **character** is one letter, number or symbol.

Your course uses this pair in two places:

1. New names for **uploaded** files. **Upload** means sending a file from your computer to the server.
2. **CSRF tokens**. A **token** is a secret random code. **CSRF** is an attack where a bad website tricks your browser into sending a form to a good website. The token stops it. More in Note 3.

```php
hash_equals($realToken, $givenToken)   // true if both texts are the same
```

It compares secrets in a safe way. A normal compare can take slightly different time for different guesses, and a clever attacker can measure that. An **attacker** is a person trying to break in.

### 5.5 time()

```php
time()          // seconds counted since 1 January 1970
time() + 3600   // one hour from now
```

A **cookie** is a small piece of text that a website saves in your browser. `setcookie()` is the function that makes one, and `time() + 3600` tells it when to **expire** (stop working). Full story in Note 7.

### 5.6 filter_var and preg_match

```php
filter_var("a@b.com", FILTER_VALIDATE_EMAIL)   // gives the email if good, false if bad
preg_match("/^[0-9]+$/", "123")                // 1 if it matches, 0 if not
```

**Validate** means check that something is correct. **Regex** (regular expression) is a tiny language for describing a pattern of text. **Match** means the text fits the pattern. Note 4 teaches this slowly.

### 5.7 json_encode

**JSON** is a simple text format for sending data, which many languages can read.

```php
echo json_encode(["exists" => true]);
```

Output: `{"exists":true}`

**Encode** means change into another form.

## Part 6: How this links to later notes

1. Associative arrays and `??` are used to read form data (Note 3) and to store `$errors` (Note 4).
2. `global $conn` appears in every database function (Notes 8 and 9).
3. `htmlspecialchars` protects your pages (Note 3).
4. `random_bytes` and `bin2hex` are used for file names (Note 6) and tokens (Note 8).

## Quiz

Write your answers on paper first. Then check below.

1. Does the browser see your PHP code?
2. What does `<?= $x ?>` mean in longer form?
3. Why do pure PHP files leave out `?>`?
4. What is the output of `echo "A" . "B";`?
5. Are `$age` and `$Age` the same?
6. `$name = "Sumi"; echo 'Hi $name';` What shows?
7. What does `(int) "7"` give?
8. In `["a", "b", "c"]`, what is at key 1?
9. What does `$list[] = "x";` do?
10. Is `10 === "10"` true or false?
11. What does `$x = $data["city"] ?? "Dhaka";` do if `city` is missing?
12. What shows: `echo 5 > 3 ? "Yes" : "No";`
13. When is `true && false` true?
14. What is the difference between `return` and `echo`?
15. Why do we write `global $conn;`?
16. What does `trim(" hi ")` give?
17. What does `empty("0")` give?
18. Why use `e()` before showing user text?
19. How many characters does `bin2hex(random_bytes(16))` give?
20. What does `json_encode` do?
21. Write a `foreach` loop that shows every item of `$colors`.
22. Write a function `double($n)` that returns the number times 2. (`*` means multiply.)

## Answers

1. No. Only the result.
2. `<?php echo $x ?>`
3. So that no accidental empty space or line is sent to the page.
4. `AB`
5. No. Names are case sensitive.
6. `Hi $name`
7. The integer 7.
8. `"b"`
9. Adds `x` to the end of the array.
10. False. The types differ.
11. `$x` becomes `"Dhaka"`.
12. `Yes`
13. Never. AND needs both to be true.
14. `echo` shows on the page. `return` gives a value back to the caller.
15. So the function can see the outside variable.
16. `"hi"`
17. `true`
18. So typed code shows as plain text and does not run.
19. 32
20. Turns PHP data into JSON text.
21. `foreach ($colors as $c) { echo $c; }`
22. `function double($n) { return $n * 2; }`
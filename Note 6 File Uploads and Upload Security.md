

Read Notes 2 to 5 first.

## Part 0: Words you need first

**Upload**: send a file from your computer to the server.

**Security**: protecting the website from harm.

**Temporary**: kept only for a short time.

**Byte**: a small unit of storage. **MB** (megabyte) is about one million bytes. Exactly, PHP code here uses `1024 * 1024`.

**Extension**: the ending of a file name, such as `.jpg` or `.png`.

**MIME type**: a standard label for the kind of a file, such as `image/jpeg` (a JPG photo) or `image/png` (a PNG picture).

**Trust**: believe without checking. In web programming, do not trust anything sent by a user.

## Part 1: The form

```html
<form action="../Controller/validate.php" method="post"
      enctype="multipart/form-data">
    <input type="file" name="StudentPhoto" accept="image/jpeg,image/png">
    <button type="submit">Send</button>
</form>
```

1. `method="post"`: a file travels in the body of the request (the hidden inside part).
2. `enctype="multipart/form-data"`: packs the data in parts so a file can travel. **Without it, the file does not arrive.**
3. `type="file"`: shows a "Choose file" button.
4. `name="StudentPhoto"`: PHP will find the file by this name.
5. `accept`: the file picker shows these kinds first. It is only a **hint**. A user can still send anything.

## Part 2: The $_FILES array

PHP puts details about uploaded files in `$_FILES`. It is a **superglobal**: a ready made array usable anywhere.

It is an array inside an array.

```php
$_FILES["StudentPhoto"]["name"];   // original file name, do not trust
$_FILES["StudentPhoto"]["type"];   // type the browser claims, do not trust
$_FILES["StudentPhoto"]["size"];   // size in bytes
$_FILES["StudentPhoto"]["tmp_name"];   // where the temporary copy is on the server
$_FILES["StudentPhoto"]["error"];   // a number saying how it went
```

`tmp_name` is short for temporary name. PHP first keeps the file in a temporary place. If you do not move it, PHP deletes it when the request ends.

### 2.1 The error numbers

A **constant** is a name for a value that never changes. PHP gives names to these numbers.

1. `UPLOAD_ERR_OK` is `0`: success.
2. `1`: the file is bigger than the limit set in PHP's settings.
3. `3`: only part of the file arrived.
4. `UPLOAD_ERR_NO_FILE` is `4`: no file was chosen.

## Part 3: Checking in the right order

The photo is **optional** (you may skip it). The order matters: cheap and basic checks come first.

1. No file chosen? Skip everything.
2. Did the upload work, and is it a real upload?
3. Is it small enough?
4. Is the content really a JPG or PNG?

```php
$errors = $errors ?? [];
$extension = "";

$file = $_FILES["StudentPhoto"] ?? null;
$hasFile = $file !== null && $file["error"] !== UPLOAD_ERR_NO_FILE;

if ($hasFile) {
    if ($file["error"] !== UPLOAD_ERR_OK
        || !is_string($file["tmp_name"])
        || !is_uploaded_file($file["tmp_name"])) {
        $errors["StudentPhoto"] = "Upload failed.";
    } elseif ($file["size"] > 2 * 1024 * 1024) {
        $errors["StudentPhoto"] = "Photo must be 2 MB or smaller.";
    } else {
        $type = mime_content_type($file["tmp_name"]);

        if ($type === "image/jpeg") {
            $extension = ".jpg";
        } elseif ($type === "image/png") {
            $extension = ".png";
        } else {
            $errors["StudentPhoto"] = "Only JPG or PNG is allowed.";
        }
    }
}
```

Step by step:

1. `$errors = $errors ?? [];` keeps the old error list, or makes an empty one.
2. `$file = ... ?? null;` takes the file details, or `null` (nothing) if missing.
3. `$hasFile` is `true` only if a file was really chosen. `&&` means AND.
4. `!== UPLOAD_ERR_OK` means "not a success". `||` means OR.
5. `is_string` checks that the temporary name is text. A tricky request could send a list.
6. `is_uploaded_file` checks that the file truly came from an upload, not some other file on the server.
7. `2 * 1024 * 1024` is 2 MB. `*` means multiply.
8. `mime_content_type` **opens the file and looks inside** to find the real type. It needs the PHP `fileinfo` extension. (Here **extension** means an add on part of PHP, a different meaning.)
9. We choose the file ending ourselves. We never take it from the user's file name.

Why not trust `name` or `type`? Someone can rename a harmful script to `cat.jpg`, or send a false type.

## Part 4: Saving safely

### 4.1 Move only when everything passed

```php
$uploadedName = "";
$destination = "";

if (empty($errors) && $hasFile) {
    $uploadedName = bin2hex(random_bytes(16)) . $extension;
    $destination = __DIR__ . "/../uploads/" . $uploadedName;

    if (!move_uploaded_file($file["tmp_name"], $destination)) {
        $errors["StudentPhoto"] = "Could not save the photo.";
        $uploadedName = "";
    }
}
```

1. `empty($errors)`: all fields, not only the photo, are correct. So we never keep photos for a failed form.
2. `random_bytes(16)` makes 16 bytes nobody can guess.
3. `bin2hex` turns them into 32 readable characters.
4. `. $extension` adds `.jpg` or `.png`.
5. `$destination` is where the file will live. **Destination** means the place to go to.
6. `move_uploaded_file` moves it there. It gives `false` if it fails.

Why a random name? Two users may both send `photo.jpg`, and one would **overwrite** (replace) the other. A user could also send a strange name to cause harm.

### 4.2 Delete if the database fails

```php
if (empty($errors)) {
    $saved = registerStudent(/* all the student values, and $uploadedName */);

    if (!$saved) {
        if ($uploadedName !== "") {
            unlink($destination);
        }
        $errors["form"] = "Registration failed.";
    }
}
```

1. `registerStudent` is the Model function that saves the student (Note 9). The text between `/*` and `*/` is a comment standing in for the real values.
2. If saving fails, the photo has no owner. Such a file is called an **orphaned** file.
3. `unlink` means delete a file.

**INSERT** is the SQL order that adds a new row.

### 4.3 Protect the uploads folder

File `uploads/.htaccess`:

```
Require all denied
```

`.htaccess` is a settings file read by **Apache**, the web server program in XAMPP. This line says: nobody may open files in this folder through the browser. PHP on the server can still read and write them.

So even if a bad file got in, nobody can run it by visiting its address.

### 4.4 Store only the name

The database gets only the text, such as `a3f9...c1.jpg`, in the `photo` column of the `people` table. The picture itself stays in `uploads/`. A **table** holds rows of data, and a **column** is one kind of information in it. This keeps the database small.

## Part 5: The whole journey

1. Form sends the file by POST with `multipart/form-data`.
2. PHP keeps a temporary copy and fills `$_FILES`.
3. PHP checks: chosen, success, size, real type.
4. All other fields are checked too.
5. If no errors: random name, move to `uploads/`.
6. Save the name in the database.
7. If saving fails, delete the file.

## Quiz

1. What form `method` is needed for upload?
2. What `enctype` is needed?
3. Is `accept` a security check?
4. Which key holds the temporary path?
5. Which two keys must not be trusted?
6. What does error `0` mean?
7. What does error `4` mean?
8. What does error `1` mean?
9. What does error `3` mean?
10. How many bytes is `2 * 1024 * 1024`?
11. What does `is_uploaded_file` check?
12. What does `mime_content_type` do?
13. Why move only when `empty($errors)`?
14. Why use a random file name?
15. Which function moves the file?
16. What does `unlink` do, and when is it used here?
17. What does `Require all denied` do?
18. What is stored in `people.photo`?
19. The photo is optional and none was chosen. Is that an error?
20. Put in order: size check, type check, no file check, success check.

## Answers

1. `post`
2. `multipart/form-data`
3. No, only a hint.
4. `tmp_name`
5. `name` and `type`
6. Success.
7. No file was chosen.
8. Bigger than the PHP upload limit.
9. Only partly received.
10. 2097152
11. That the file really came from an upload.
12. Looks inside the file to find its real type.
13. So failed forms leave no files behind.
14. To stop overwriting and harmful names.
15. `move_uploaded_file`
16. Deletes a file. Used when the database save fails.
17. Stops anyone opening the folder's files through the browser.
18. Only the file name.
19. No.
20. No file check, success check, size check, type check.
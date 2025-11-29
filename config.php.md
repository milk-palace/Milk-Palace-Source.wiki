Database Connection Guide (PHP + PDO)

This document explains how the database connection script in this project works and how to use it in other PHP files. The goal is to provide a simple, reliable, and consistent way to interact with a MySQL/MariaDB database using PDO.


**Overview**

The project uses PHP's PDO extension to handle database connections.
PDO provides a unified interface for database operations and supports prepared statements, which improves security and reduces SQL injection risks.

The connection code is isolated in a dedicated file so it can be reused across multiple pages.

**File**: config.php

<?php  
session_start();  
  
$host = "[sqlserver]";  
$dbname = "[database name]";  
$username = "[cPanel/DB Username]";  
$password = "[cPanel/DB Password]";  
  
try {  
    $pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=utf8mb4", $username, $password);  
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);  
} catch(PDOException $e) {  
    die("Database connection failed: " . $e->getMessage());  
}  
?>

**What this file does**

1. Starts a PHP session (session_start()).
2. Creates a new PDO connection using the specified credentials.
3. Sets PDO to throw exceptions if an error occurs.
4. Stops the script immediately if the connection fails.

The $pdo variable becomes a global database handler available to any file that includes this one.

Including the Connection File

**To use the connection in another PHP file:**

require_once "config.php";

This ensures the database connection is initialized and the $pdo object becomes accessible.

**Running Queries**

_SELECT Example_

require_once "config.php";

$stmt = $pdo->prepare("SELECT * FROM users");
$stmt->execute();

$users = $stmt->fetchAll(PDO::FETCH_ASSOC);

// $users now contains an array of rows

**INSERT Example**

require_once "config.php";

$stmt = $pdo->prepare("INSERT INTO users (username, email) VALUES (?, ?)");
$stmt->execute(["alice", "alice@example.com"]);

Prepared statements are used here to safely pass parameters.

**Error Handling**

PDO is configured to throw exceptions. You can optionally wrap your queries:

try {
    $stmt = $pdo->prepare("SELECT * FROM example");
    $stmt->execute();
} catch (PDOException $e) {
    echo "Database error: " . $e->getMessage();
}

This allows you to manage errors without terminating the entire script.

**Security Notes**

Do not upload real database credentials to public repositories.

Use placeholders, environment variables, or a local configuration file excluded via .gitignore.

Avoid using high-privilege database accounts.

Testing the Connection

You can test the setup by creating a simple script:

<?php
require_once "config.php";
echo "Connection successful.";
?>

If the database details are valid, the script will run without errors.
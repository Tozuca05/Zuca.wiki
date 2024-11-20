# Zuca Store – Style Guide

## Introduction
This guide outlines the coding standards and style rules to be followed while developing the Zuca Store project. Adhering to a unified style ensures maintainability, readability, and collaboration efficiency across the entire team.

## 1. Code Formatting

To maintain clean and readable code, **Laravel Pint** is used as our code linter and formatter. It follows the [PSR-12](https://www.php-fig.org/psr/psr-12/) coding standards by default, ensuring all PHP code in the project adheres to widely accepted conventions.

### What is Laravel Pint?

**Laravel Pint** is a zero-configuration, opinionated PHP code linter built on top of [PHP-CS-Fixer](https://cs.symfony.com/). It is designed to automatically format your PHP code according to predefined standards, helping developers write consistent and clean code across all files in the project.

## 2. Installation

Make sure **Laravel Pint** is installed as part of your development environment. You can add Pint to your project using Composer:

```bash
composer require laravel/pint --dev
```

## 3. Running Laravel Pint
To execute Laravel Pint and automatically fix any formatting issues in your project, run the following command:
```bash
./vendor/bin/pint
```
Laravel Pint will scan your project's PHP files and automatically apply the necessary formatting based on the PSR-12 standard. If you want to see what changes Pint would make without applying them, use the --test flag:
```bash
./vendor/bin/pint --test
```
This command will display the files that do not adhere to the coding standards without making any changes.

## 4. Code Style Rules
The following are some key points from PSR-12 that must be followed across all PHP files in the project:

Use spaces for indentation, not tabs. Each indent level should be 4 spaces.

Lines should not exceed 80 characters whenever possible.

Always use strict typing in your files:

```php
declare(strict_types=1);
```
Class and function braces should always open on a new line:
```php
class Example
{
    public function test()
    {
        // Code here...
    }
}
```
Ensure that there is exactly one blank line between namespace declarations and the first class or function in the file.

Put this command before push to git!!
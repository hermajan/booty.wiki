<i id="wiki-icon">🏗️</i>
<p id="wiki-perex">How to use template.</p>

To use Booty in your project, you need to include the compiled CSS and JS files in your HTML.

## Basic HTML Structure

Here is a minimal example of how to structure your HTML page with Booty:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Booty Website</title>
    
    <!-- Include Booty and Bootstrap styles -->
    <link rel="stylesheet" href="path/to/booty/css/libraries.css">
    <link rel="stylesheet" href="path/to/booty/css/booty.css">
</head>
<body>

<header id="navbar" class="navbar navbar-dark navbar-expand-md">
    <div class="container-fluid">
        <a href="/" class="navbar-brand">My Site</a>
        <!-- Navbar content -->
    </div>
</header>

<main id="main">
    <div class="container-fluid">
        <div class="row">
            <article class="col-md-9" id="content">
                <h1>Welcome</h1>
                <p>Hello world!</p>
            </article>
            
            <aside class="col-md-3" id="menu">
                <!-- Sidebar content -->
            </aside>
        </div>
    </div>
</main>

<footer id="footer">
    <div class="container-fluid">
        <p>&copy; 2023 My Site</p>
    </div>
</footer>

<!-- Include Bootstrap and Booty JS -->
<script src="path/to/booty/node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
<script src="path/to/booty/js/booty.js"></script>
</body>
</html>
```

## JavaScript Features

Booty includes a small utility script `booty.js` that helps with:

### Active Menu Links
The `menuActiveLinks(chapter)` function can be used to automatically add the `active` class to navigation links based on the current URL.

```javascript
// Initialize active links for a specific menu chapter
menuActiveLinks("default");
```

It looks for elements with IDs following the pattern `#{chapter}-{page}` or `#{chapter}-{anchor}`.

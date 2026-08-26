<i id="wiki-icon">🪾</i>
<p id="wiki-perex">Built-in support for the <a href="https://twig.symfony.com/">Twig template engine</a>, a flexible, fast, and secure template engine for PHP.</p>

## Layout File

The main layout is located at `examples/twig/@layout.twig`. It provides a structured way to build your pages using blocks and included files.

### Available Parameters

When rendering a page with `@layout.twig`, you can provide the following parameters:

* `webName`: The name of your website.
* `color`: Theme color (e.g., `#b00071`).
* `description`: Meta description for SEO.
* `author`: Meta author tag.
* `robots`: (Optional) Robots meta tag.
* `title`: Page title.
* `basePath`: The base path to your assets.
* `navbarFile`: Path to the navbar Twig file.
* `menuFile`: Path to the sidebar menu Twig file.
* `footerFile`: Path to the footer Twig file.

### Blocks

You can override these blocks in your templates:

* `content`: The main content of the page.
* `header`: (Optional) Overrides the default jumbotron header.
* `title_tag`: (Optional) Content for the `<h1>` tag in the default header.
* `perex`: (Optional) Lead text in the default header.
* `scripts`: (Optional) Additional scripts at the end of the page.

## Example Usage

In your PHP file:

```php
$loader = new \Twig\Loader\FilesystemLoader('/path/to/templates');
$twig = new \Twig\Environment($loader);

$parameters = [
    'webName' => 'My Site',
    'basePath' => '/path/to/booty',
    'navbarFile' => 'navbar.twig',
    'menuFile' => 'menu.twig',
    'footerFile' => 'footer.twig',
    // ... other parameters
];
echo $twig->render('default.twig', $parameters);
```

In your `default.twig`:

```twig
{% extends "@layout.twig" %}

{% block content %}
    <h1>Welcome to My Site</h1>
    <p>This is the main content area.</p>
{% endblock %}
```

# Latte Templates

Booty comes with built-in support for the [Latte template engine](https://latte.nette.org/), making it ideal for PHP projects.

## Layout File

The main layout is located at `examples/latte/@layout.latte`. It provides a structured way to build your pages using blocks and included files.

### Available Parameters

When rendering a page with `@layout.latte`, you can provide the following parameters:

* `webName`: The name of your website.
* `color`: Theme color (e.g., `#b00071`).
* `description`: Meta description for SEO.
* `author`: Meta author tag.
* `robots`: (Optional) Robots meta tag.
* `title`: Page title.
* `basePath`: The base path to your assets.
* `navbarFile`: Path to the navbar Latte file.
* `menuFile`: Path to the sidebar menu Latte file.
* `footerFile`: Path to the footer Latte file.

### Blocks

You can override these blocks in your templates:

* `content`: The main content of the page.
* `header`: (Optional) Overrides the default jumbotron header.
* `perex`: (Optional) Lead text in the default header.
* `scripts`: (Optional) Additional scripts at the end of the page.

## Example Usage

In your PHP file:

```php
$latte = new Latte\Engine;
$parameters = [
    'webName' => 'My Site',
    'basePath' => '/path/to/booty',
    'navbarFile' => '#navbar.latte',
    'menuFile' => '#menu.latte',
    'footerFile' => '#footer.latte',
    // ... other parameters
];
$latte->render('default.latte', $parameters);
```

In your `default.latte`:

```latte
{layout '@layout.latte'}

{block content}
    <h1>Welcome to My Site</h1>
    <p>This is the main content area.</p>
{/block}
```

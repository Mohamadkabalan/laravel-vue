# Bagisto Storefront Customisation

An early-stage customisation of the [Bagisto](https://bagisto.com) e-commerce platform. The default Shop theme's layout has been replaced with a custom marketplace design, and customer login now goes through a Vue component that posts to a JSON endpoint.

**Built on Bagisto 1.3.x by Webkul (MIT)**, a Laravel 8 and Vue.js e-commerce framework. Nearly all of this repository, including everything under `packages/Webkul/`, `app/`, `config/`, the changelogs and the contributor docs, is upstream Bagisto code. The project's changes are limited to the files listed below.

## Changes on top of Bagisto

- **Shop layout** (`packages/Webkul/Shop/src/Resources/views/layouts/`): new `master`, `header/index`, `header/category-nav` and `footer/index` Blade templates for a marketplace-style header, category navigation and footer
- **Shop styles** (`packages/Webkul/Shop/src/Resources/assets/sass/app.scss`): the stylesheet was replaced with the new design's styles, and the compiled `publishable/assets` were rebuilt
- **AJAX login**:
  - new `components/Login.vue`, registered in the Shop `app.js`
  - `Customer/src/Http/Controllers/SessionController@create` returns JSON responses (success, invalid credentials, inactive or unverified account) instead of redirects
- **Config**: `config/imagecache.php` and `config/scout.php` adjusted
- Many default Shop views were removed: cart, checkout, product pages, customer account, emails and search

## Stack

PHP 7.3/8, Laravel 8, Bagisto 1.3.x, Vue 2, Laravel Mix, MySQL.

## Getting started

Follow Bagisto's standard installation:

```bash
composer install
cp .env.example .env      # set DB credentials
php artisan bagisto:install
```

Then build the Shop package assets from `packages/Webkul/Shop` with `npm install && npm run prod`.

## Status

Work in progress. The Shop views listed above were deleted and not replaced, so most storefront pages beyond the layout and login will not render.

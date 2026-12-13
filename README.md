# Luxe Bites

A fine-dining food ordering website with a scroll-driven hero, a live cart, a layered coupon system and a full admin panel for running orders and deliveries.

| | |
|---|---|
| **Author** | Hanzala ul haq |
| **Date** | August 2026 |
| **Built with** | PHP, MySQL, Bootstrap 5, jQuery |

## 1. About the project

Luxe Bites is an online ordering platform for an upscale restaurant. Customers browse the menu by category, build an order, apply a discount code and have the food delivered. The restaurant team manages the menu, orders, delivery riders and coupons from an admin panel, with no code changes needed.

I wanted it to feel closer to a restaurant's own brand than to a generic delivery app. That led to a dark theme with gold accents, and to a home page hero where the featured dish splits down the middle as you scroll, opening up to reveal the menu underneath.

## 2. What it does

### For customers

- A home page with a scroll-driven 3D hero and a selection of featured dishes.
- A full menu with category filtering. Switching categories updates the list without a page reload.
- A cart that adds, updates and removes items without reloading the page, with totals recalculated on the spot.
- Checkout as a guest or with an account, using a name, email, phone number and delivery address.
- Registration, login and an orders page with past orders.
- Order tracking with a status timeline, from pending through to delivered.
- Three kinds of coupon, covered in the Coupons section below.
- A "My Discounts" page that lists the codes available to the signed-in customer.

### For the restaurant (admin panel)

- A dashboard with order counts and revenue.
- Order management: view an order, move it through its statuses and assign a delivery rider.
- Full menu management: add, edit and delete dishes, with image upload.
- Category management.
- Rider profiles, with a photo and contact details.
- A customers list.
- Coupon management for all coupon types.

An order can be pending, confirmed, preparing, out for delivery, delivered, cancelled or rejected. Each change is recorded, which is what feeds the tracking timeline.

## 3. Tech stack

| Layer | What I used |
|---|---|
| Frontend | HTML5, CSS3, JavaScript, jQuery 3.7, Bootstrap 5.3, Font Awesome |
| Backend | PHP 7.4 or newer, object-oriented (separate classes for the menu, orders, coupons, riders, users and admins) |
| Database | MySQL / MariaDB through PDO with prepared statements |
| Security | CSRF tokens on forms and cart actions, bcrypt password hashing, output escaping |
| Local server | XAMPP (or any Apache, PHP and MySQL stack) |

## 4. Folder structure

```
Luxe Bites/
  index.php, menu.php, cart.php, checkout.php,
  login.php, register.php, logout.php,
  orders.php, tracking.php, my-discounts.php
  admin/             admin panel (dashboard, orders, menu, categories,
                     riders, users, coupons)
  api/               AJAX endpoints for the menu, cart, coupons and orders
  includes/          configuration, database connection and PHP classes
  assets/            css, js and images
  uploads/           images uploaded from the admin panel
  database.sql       schema and sample data
```

## 5. Running it locally

1. Install XAMPP (PHP 7.4 or newer) and start Apache and MySQL.
2. Copy the project folder into `htdocs`.
3. Create the database and import the schema. Either run `mysql -u root -p < database.sql` from the project folder, or open phpMyAdmin, create a database called `luxe_bites` and import `database.sql`.
4. Open `includes/config.php` and check the settings. The defaults are user `root` with an empty password, which is what XAMPP uses out of the box. Set `APP_URL` to match the name of the folder you copied the project into.
5. Open the site:

```
http://localhost/restaurant/
```

Replace `restaurant` with the actual folder name, and keep it the same as `APP_URL` in the config file.

## 6. Admin access

The admin panel is at:

```
http://localhost/restaurant/admin/login.php
```

The sample data creates one admin account:

| Username | Password |
|---|---|
| admin | admin123 |

This is only there so the project can be explored. Change it before putting the site anywhere public.

Customers register themselves from the site, so there are no sample customer accounts.

## 7. Coupons

Every coupon is a percentage discount with an expiry date and an optional usage limit. There are three types:

| Type | Who can use it |
|---|---|
| Public | Anyone with the code. Meant to be advertised. |
| Private | Anyone with the code, but it is not advertised, so it can be shared with chosen customers. |
| Exclusive | One specific customer account. It appears on that customer's "My Discounts" page. |

The sample data includes five coupons: `WELCOME10`, `LUXE20`, `VIP25`, `FLASH15` and `EXCLUSIVE30`. Their expiry dates are fixed in `database.sql` and some have already passed, so update them from **Admin > Coupons** (or in the SQL file before importing) to try the discount flow.

## 8. Database

There are nine tables and two views.

| Table | Purpose |
|---|---|
| `users` | Customer accounts |
| `admin` | Admin accounts |
| `categories` | Menu categories and their display order |
| `menu_items` | Dishes with prices, images, and featured and priority flags |
| `coupons` | Discount codes with type, assigned customer, usage limit and expiry |
| `riders` | Delivery riders |
| `orders` | Customer details, totals, coupon, status and assigned rider |
| `order_items` | The dishes in each order, with the price at the time of purchase |
| `order_status_history` | Every status change, which feeds the tracking timeline |

The views `featured_menu` and `active_public_coupons` simplify a couple of common queries.

## 9. Known limitations and next steps

This version is a working prototype, and a few areas are deliberately kept simple. These are the items I would tackle first before a real launch.

- **Payments.** There is no payment gateway. Checkout collects delivery details and places the order, and the card logos shown on the page are decorative. Until a provider such as Stripe or PayPal is added, payment would have to be taken on delivery.
- **Offers page.** The footer links to an `offers.php` page that has not been built yet.
- **Delivery fee and tax.** Totals are item prices minus any coupon. There is no delivery charge or tax calculation.
- **Minimum order value.** Coupons cannot yet require a minimum order amount.
- **Production settings.** Error display is switched on and the timezone is set to New York for development. Both should be changed in `includes/config.php` for a live site, along with the default admin password.
- **Hardening.** Login rate limiting and stricter checks on uploaded images would come before a public release.
- **Emails.** Order confirmations and status updates are not emailed.
- **Live tracking.** The tracking page shows the current status when it loads but does not refresh by itself.
- **No automated tests.** Everything was checked by hand.

## 10. Credits

- Bootstrap, Font Awesome and jQuery, loaded from public CDNs.
- The dish and rider photos in `assets/images` are sample images for demonstration.

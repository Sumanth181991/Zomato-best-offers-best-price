# Best Offers, Best Price

Search a dish, compare what you would actually pay at different restaurants, build a cart and finish the order in Zomato.

I built this without writing code by hand: I described what I wanted to Claude, checked previews, tested on my phone and asked for changes.

> All screenshots use made-up restaurants, addresses and prices.

## 1. Header and search

<img src="images/1-header.png" width="390" alt="Header with search box and refresh button">

- Type any dish and tap **Search**.
- The round button at the top right starts fresh: it clears the search and cart and reloads your addresses.

## 2. Delivery address

<img src="images/2-address.png" width="390" alt="Delivering to box">

- Shows where the order will go. The first saved Zomato address is picked for you.
- The delivery rider calls the number on your Zomato account.

## 3. Change address

<img src="images/3-change-address.png" width="390" alt="List of saved addresses">

- Tap **Change** and pick another saved address. The page cannot read your GPS location.
- Changing it clears the cart and searches again for that address.

## 4. Results

<img src="images/4-results.png" width="390" alt="Restaurants sorted by final price">

- Up to 6 restaurants, sorted by the final amount after offers. The cheapest is marked **Lowest payable**.
- Each card shows the matched dish, rating, coupon and delivery time. Check the dish name, since portions differ.
- Use **Add to cart**, **View menu** or **Open in Zomato**.

## 5. Restaurant menu

<img src="images/5-menu.png" width="390" alt="Restaurant menu with ADD buttons">

- Search within the menu and tap **ADD** on any dish.
- Dishes that need extra choices say **Choose in Zomato**.

## 6. Cart

<img src="images/6-cart.png" width="390" alt="Cart with item prices, total and coupon note">

- Change quantities with **−** and **+**, type a number (up to 20) or tap **Remove**.
- **To pay** is Zomato's total for a UPI payment, after the coupon.
- The dotted note appears only when a coupon applies. If Zomato shows a different total, tap **Apply** on that coupon there.
- **Open in Zomato** takes the cart to the app, where you pay.

## 7. View cart bar

<img src="images/7-view-cart.png" width="390" alt="View cart bar">

- Stays at the bottom of the screen once you add an item.
- Tap it to jump to the cart.

## 8. Replace cart

<img src="images/8-replace-cart.png" width="390" alt="Replace your cart pop-up">

- One cart holds items from one restaurant.
- Adding from another restaurant asks before replacing your cart.

## How to build your own

1. In Claude, connect **Zomato** under Settings, then Connectors.
2. Ask for the page in plain words, for example: "Build a page where I search a dish and see restaurants sorted by the final Zomato price."
3. Add one change at a time, for example: "Add a cart with plus and minus buttons" or "Let me pick my saved delivery address."
4. Ask for a preview before each change, then test it on your phone.

## Good to know

- `index.html` is the whole page. It runs as a Claude artifact with the viewer's own Zomato connection, so opening the file by itself will not load prices.
- Checking prices creates carts, which may replace the cart already in your Zomato account.
- Personal learning project. Not affiliated with or endorsed by Zomato.

# Changelog

## 2.1.4
- New: Theme settings → Store name → Store name on the site. The header, footer and menus show it instead of the name in Shopify settings (it starts as Valise). The password page still shows the name in Shopify settings.

## 2.1.3
- **Fixed: ticked add-ons were not added to the cart.** The add-ons offered under Add to cart (upsell checkboxes) were skipped when Add to cart was pressed, so only the product went into the cart. They are now added with it.

## 2.1.2
- **Fixed: every add to cart was recorded twice** in Meta (and Google Ads). Shopify's pixels count a product form submit as an add to cart and count the cart request too, and Add to cart submitted its form before sending the request. Add to cart, the sticky bar and quick add now add straight from the click, without submitting the form, so each add is recorded once. Pressing Enter in the quantity box still adds once.

## 2.1.1
- Fixed: upsells were hidden on stores where Shopify has no product suggestions yet, which is every new store. The upsell blocks, Frequently bought together, the product recommendations section and the cart suggestions now show other products from the same collection, or from the whole store, until Shopify has suggestions.
- Products you pick in an upsell are now always shown, whatever the Products setting says.
- While Frequently bought together shows these fallback products, it uses its own heading (Complete the look by default), so it never claims they are bought together.
- The product page now has a Pair it with block after the buy buttons.
- The product page now ends with an FAQ section with four different questions.

## 2.1.0
- Five new upsell types, all optional. On the product page, under Add block → Upsells:
  - Pair it with: products with their own add button, as rows, a spotlight box, a slider of cards, or rows with a Quick view button.
  - Product add-ons: extras that go to the cart together with the product, as checkbox rows, tiles that show a check, or cards with a switch.
  - Offer banner: an image or icon, a heading and a line of text for a real offer, in a dashed, filled or outlined frame.
  - Free shipping progress: a bar with a "You" marker that updates when the cart changes.
- New Bundle builder section: shoppers fill a set number of slots from one or more collections and add the whole bundle in one click. The new bundle page template uses it.
- Ticked add-ons now go to the cart together with the main product.
- Setup guide: a new Upsells and bundles section, in English and Arabic.

## 2.0.1
- Fixed the homepage showing a 404 after uploading the theme: Shopify rejected the Bento grid section because its Columns on desktop slider had only two values, which also stopped the homepage template from loading. The slider now goes from 2 to 4 columns.

## 2.0.0
- New design: Valise now presents bags like objects in a gallery, with its own homepage, header, product cards, product page, collection page and footer.
- New sections: Rooms (one bag per screen, the page takes each room's color), Product room (the product page as a room with a museum label, tinted by the chosen color), Product views, Wall text, Catalogue entry, Hall (a salon wall of products), Page intro, Visitor book, Gallery header (with a full-screen Index) and Colophon footer.
- Product cards: a new Museum label layout, on by default.
- Collection page: Salon wall grid option and a setting to hide the title when a Page intro is used.
- Five new presets: Gallery, Nocturne, Terracotta, Salon and Stone.
- New fonts: Gloock and EB Garamond, with Aref Ruqaa and Scheherazade New for Arabic.
- Missing photos show drawn leather bags on plinths.
- The previous slideshow, header and footer are still available as sections.

## 1.0.0
- First release of Valise, a theme for handbag, leather goods and travel bag brands.
- Five style presets: Valise, Cognac, Noir, Voyage and Bordeaux.
- Bundled fonts: Josefin Sans, Newsreader and Marcellus for headings, Figtree for text, with IBM Plex Sans Arabic and Markazi Text for Arabic.
- Slideshow: zoom reveal between slides, text in a thin frame that draws itself, slides with two photos side by side, a second button, and a next button with a timer ring and the slide number.
- New section: A closer look, a pinned bag photo whose numbered points, lines and labels appear one by one as shoppers scroll. Phones show the points as a numbered list.
- New product blocks: Bag size (measurements with a drawing, what fits inside and ways to carry, all ready for metafields) and Initials (a live leather tag preview, optional foil choices, saved on the order).
- Featured products: large underlined words as tabs, and a View all button under the products.
- Header: country and currency selector on desktop. Announcement bar: message at the start and a countdown at the end, with labels under the numbers.
- Product cards: badges as small text, and new icons for features and accordions (bag, wallet, key, laptop, personalization).
- Missing photos show line drawings of bags in studio light, matched to the product name when it says the bag type.
- Includes every section from the shared engine.

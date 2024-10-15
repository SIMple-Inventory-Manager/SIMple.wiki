## Overview
Using SIMple should be—well—simple. Getting started should look something like this:

 1. Add one or more locations using [the Location page](#location)
 2. Add one or more products using[ the Product page](#product)
 3. Quickly manage inventory using [the Home page](#index/summary)

That's it! Easy, right? However, there are a few things you should know.


[diff_views_sm.webm](https://github.com/user-attachments/assets/e2986c52-9b65-4e89-95e1-30993b01821f)

### Index/Summary
[summary_quick_sort_sm.webm](https://github.com/user-attachments/assets/cab6bab0-0d90-40ca-8b21-eb6df87b5013)

The index page functions as a "quick-menu". All items in the inventory are listed as buttons, which can be clicked to bring up a "Quick Edit" menu, which allows for adding or removing specific amounts of the item. Once the item's quantity reaches a user-defined threshold, the button will turn yellow, indicating it's time to reorder the product. If the item is not restocked after reaching half the threshold will make the button turn orange, and if the product runs out completely, the button will turn red.

[reorder_restock_sm.webm](https://github.com/user-attachments/assets/51d52bc3-9f9c-49cd-873d-806fdfdddfc7)


It is also possible to scan the item's UPC (or other identifying barcode) to automatically remove a user-specified amount from that item's inventory without needing to click any buttons.

[upc_quick_take.webm](https://github.com/user-attachments/assets/3aafaec7-9fb8-4f2a-93f0-ab0cc20375b2)


### Products

The products page is for adding or editing product information. 

[add_prod.webm](https://github.com/user-attachments/assets/33af6b74-8c40-461e-a8d7-15508fbac44c)

Each product <b>requires</b> the following information when being added:
<table class="table">
    <tr><td class="reference">Name</td><td>The product's name</td></tr>
    <tr><td class="reference">UPC</td><td>A barcode associated with the product</td></tr>
    <tr><td class="reference">Amount</td><td>The amount currently on-hand</td></tr>
    <tr><td class="reference">Quick Take</td><td>A "quick take" amount (more information below)</td></tr>
    <tr><td class="reference">Reorder At</td><td>The threshold amount of on-hand inventory before reordering more (more information below)</td></tr>
    <tr><td class="reference">Location</td><td>Where the item "is"</td></tr>
</table>
The following information is recommended, but not required:
<table class="table">
    <tr><td class="reference">Reorder Amount</td><td>The amount in a new box (more information below)</td></tr>
    <tr><td class="reference">Categories</td><td>One or more categories</td></tr>
    <tr><td class="reference">Vendor, Reorder From</td><td>The vendor of the item, along with a url</td></tr>
    <tr><td class="reference">Purchase Cost</td><td>The cost to buy the item</td></tr>
    <tr><td class="reference">Sale Price</td><td>The price the item sells at</td></tr>
</table>
These values can be set at any time using the item's Edit menu in the Products page.

[edit_prod_sm.webm](https://github.com/user-attachments/assets/213b0c85-7f3c-45ea-8b21-04f4e9be6fa9)


It is possible to sort items based on location, category, or the item's UPC. 

[prod_quick_sort_sm.webm](https://github.com/user-attachments/assets/0a372d17-0c29-4871-9067-9a3b7afb46d0)

Similarly to the Summary page, items that are running low will also turn yellow, orange, or red, depending on stock levels.

### Locations
[new_edit_loc_sm.webm](https://github.com/user-attachments/assets/d3ae7031-9022-4118-893d-0c564ec6e155)

The locations page is for adding or removing locations.

### Settings
[add_categories_sm.webm](https://github.com/user-attachments/assets/5aca3ea9-b02a-4c5d-9d56-bb825d984105)

The settings page currently only allows you to add categories for filtering and set a default location filter for the Index and Products pages. Check the roadmap for future planned additions to the Settings page.
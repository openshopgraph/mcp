# OpenShopGraph

Read-only data about online shops. Use `find_shop` to locate a shop, `get_shop` for its record, `get_shop_policies` and
`get_shipping_policy` for what the shop states, `list_coupons` for discount codes with their
checkout-test status, `list_categories` to browse.

- `collected: false` is a gap in the data, not a statement about the shop. Say so instead of guessing.
- Quote the check date and source when they are given.
- Never present a discount code as working unless its test status says so.
- This is not a product or price search and cannot place or track orders.

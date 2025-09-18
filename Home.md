# Disable a WooCommerce Payment Gateway Based on Checkout Field

Sometimes you need to **disable a specific payment gateway** if a customer chooses a certain option at checkout (e.g. “Request Invoice”). WooCommerce allows this with the `woocommerce_available_payment_gateways` filter.

---

## Example: Disable `snappi_gateway` if `billing_invoice = y`

Some plugins save extra checkout fields (like an invoice option) into the `post_data` payload during checkout. That means you need to **parse the `$_POST['post_data']` string** to access them.

### PHP Snippet

```php
<?php
/**
 * Disable Snappi Gateway when invoice is selected
 */
add_filter( 'woocommerce_available_payment_gateways', function( $available_gateways ) {
    if ( is_admin() ) {
        return $available_gateways;
    }

    // Parse checkout fields from AJAX "post_data"
    if ( isset( $_POST['post_data'] ) ) {
        parse_str( $_POST['post_data'], $post_data );

        // Adjust "billing_invoice" and "y" to match your plugin's field name/value
        if ( isset( $post_data['billing_invoice'] ) && $post_data['billing_invoice'] === 'y' ) {
            if ( isset( $available_gateways['snappi_gateway'] ) ) {
                unset( $available_gateways['snappi_gateway'] );
            }
        }
    }

    // Also cover the "Pay for Order" page
    if ( is_wc_endpoint_url( 'order-pay' ) && isset( $_GET['order_id'] ) ) {
        $order = wc_get_order( absint( $_GET['order_id'] ) );
        if ( $order && $order->get_meta( 'billing_invoice' ) === 'y' ) {
            unset( $available_gateways['snappi_gateway'] );
        }
    }

    return $available_gateways;
}, 20 );
```

---

## Notes

- `billing_invoice` is just an example.  
  Your plugin may use a different key (e.g. `_billing_invoice`, `invoice_needed`, etc.).

- The value `"y"` is also plugin-dependent.  
  Some plugins may save `"yes"`, `"on"`, `"1"`, etc.

- To debug what your plugin saves, add this snippet temporarily:

```php
add_action( 'woocommerce_checkout_process', function() {
    if ( isset( $_POST['post_data'] ) ) {
        parse_str( $_POST['post_data'], $post_data );
        error_log( print_r( $post_data, true ) );
    }
});
```

Then check `wp-content/debug.log`.

---

✅ With this approach, you can flexibly disable any payment gateway depending on custom checkout field values.

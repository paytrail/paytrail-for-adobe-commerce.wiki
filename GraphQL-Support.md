# GraphQL Support

* There is now GraphQL support added for Paytrail for Adobe Commerce. The module adds additional data to the Place Order GraphQL response. If Paytrail payment method is selected, the module calls Paytrail service and initiates a payment session for the order. After getting a payment token, the customer is redirected to Paytrail hosted payment page.
* module was created to support PWA storefront, but it can be used with any storefront that supports GraphQL. You can find example of PWA storefront integration from [here](https://github.com/paytrail/paytrail-for-adobe-commerce-pwa-studio)

## installation:
in the graph-ql module wiki you can find installation instructions:
[paytrail/paytrail-for-adobe-commerce-graphql/wiki/installation](https://github.com/paytrail/paytrail-for-adobe-commerce-graphql/wiki/Installation)

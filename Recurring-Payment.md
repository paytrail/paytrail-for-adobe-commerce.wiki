# Overview
Paytrail Recurring payment offers merchants the ability to create and sell a products as a service in Magento. By assigning a recurring payment schedule to any existing Magento product you'll convert it to a recurring payment product which only logged in customers may purchase. Any order that contains one of these products will be recreated and billed automatically with the same product in it while products without recurring schedule are removed.

# How recurring payment system works
Recurring payment works off of a product attribute "Recurring Payment Schedule". When a product contains a schedule attribute the following will happen with the product: Only logged in customers are able to buy the product, the product can only be bought via a credit card token stored to Magento, an automatic cronjob will create a new order for the customer based on the product 7 days before the next schedule date is reached. The calculation starts from the date of the initial order, customer receives an email warning of the upcoming order. When the schedule date is reached, recurring payment will automatically pay the order using a Merchant Initiated Transaction (MIT).

## Creating recurring payment profiles
To give Merchants better control over the recurring payment system they can create and update the available schedules for the recurring payment provided by the module. To start with the module provides Weekly and Monthly -schedules as default schedules.
* To modify or add new schedules log into admin, navigate to "Sales" → "Subscriptions" → "Profiles".
* You can edit the profiles by using the link to the right side of the grid to edit an existing profile "View". By clicking the "Add New Profile" button you can create a completely new schedule. (Image 1)
* All schedules have four different attributes. A name, description, interval and unit. (image 2)
> 1. Name - is used to distinguish schedules when selecting one on product edit pages (*required*)
> 2. Description - is an informative field that is visible to admin users only when viewing a schedule.
> 3. Schedule triggered every X - Interval field, this field works together with unit field to give you the ability to tailor schedules suitable for your shop.
> 4. Schedule time measured in - is a measure parameter field, this field is a dropdown where you can choose every what time interval schedule should be measured

For example if you want a a payment to occur ever two weeks. You would set the "Schedule triggered every X" field to 2 and the "Schedule time measured in" field to "weeks". Remember to use Integer numbers and the highest unit of time you can. Especially when using months to avoid payments skipping over a month or being billed multiple times in a month.

Note: Over time monthly payments made on 29th, 30th or 31st will drift to 28th date as their payment date. Due to the number of days in each month.
![image_1](https://github.com/paytrail/paytrail-for-adobe-commerce/assets/85225665/4855ef42-dd7d-4a2d-8c4d-b27b23d452a0)
![image_2](https://github.com/paytrail/paytrail-for-adobe-commerce/assets/85225665/5238e701-5c4f-4f4f-93c7-9cbb6ac5b83f)

## Saving a profile to a product
To add a Schedule to a given product. Navigate to Admin → Catalog → Products and select the product you wish to edit. On the edit page locate the "Recurring payment schedule" attribute and select a profile from the drop down. Once you have selected a profile save the product. The product is now a recurring payment product.

## Automatic renewal of the order
Every order with recurring payment products starts it's renewal 7 days before the next order billing date. At that time a background operation will create an order into pending payment status and send an email notification to the end user about the upcoming order. On the day of the renewal an automatic operation will trigger the payment on the user's card.

# Managing Recurring Payments from Magento admin
## Cancelling a payment
* Navigate to Magento Admin → Sales → Subscriptions → Payments.
* Use the attached tools on the page to find a subscription you wish to cancel  (image 3)
* then click select link on the right of that subscription "Select".
* Click "View"
* On the new page at the top of the page click "Stop Schedule" and "Ok" to confirm it. (image 4)
* Subscription should now be cancelled

![image_3](https://github.com/paytrail/paytrail-for-adobe-commerce/assets/85225665/52f2318c-2f7c-4740-b7b5-57152ea4dbc8)
![image_4](https://github.com/paytrail/paytrail-for-adobe-commerce/assets/85225665/88db21ec-2bb4-49bd-83e0-fb80a53576cf)

## Product price updates
When a recurring order is made the prices of the products inside the Recurring Order are going to be updated to prices that are valid at the moment of the order's creation. This means all prices for the order are updated regardless of the source. All of the price updates are silent, meaning Customer does not receive any warning messages about the updated product price.

### Regular price change example
* Customer orders a product for 8 €/month on 15:th of August.
* On 22:nd of August the price of the product is changed to 10 €/month
* on 8th of September A new order is created in a "Pending" status. 
> Result: Product costs 10 € in the next order.

### Cart price rule discount example
* There is an active cart price rule in Magento for 22:nd of August to 30th of August.
* Customer orders a product for 8 €/month and receives a 2 € discount, paying 6 € in the end.
* On 15th of September when the order is being remade. The cart price discount is automatically removed  from the order
> Result: Product costs 8 € in the next order

# Managing Recurring Payments from customer view
Recurring Payment system gives customer the ability control their own subscriptions through Magento's customer pages feature. To do so a customer must log in and navigate to their own pages in Magento under customer/account/ page. Once logged in there is a new field in the customer side menu called "My Subscriptions". Clicking on the menu opens a list of subscriptions the customer has both active and inactive. To the right side of each row is a dropdown from which the customer is able to:
* view the last order of the subscription.
* stop subscription.
* change, delete credit card assigned to subscription or add new credit card and assign it to subscription.

![image_5](https://github.com/paytrail/paytrail-for-adobe-commerce/assets/85225665/028ec770-3f39-4db1-81bd-323e06caaa19)

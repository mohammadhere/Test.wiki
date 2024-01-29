To manage and define the order mechanism, we have a status and a tag. Status, for host orders and tags for carts.<br>
* Order: Any Commodity requested by a customer, we call it an `order`.<br>
* Each customer requests a `Cart`, the components of which are orders.<br>
# Tags
* The `orders` of each `Cart` can be sent to different suppliers and each supplier sees only its own orders.<br>
* Each `Cart` can have one of three statuses: `sent`, `processing` or `denied`.<br>
* Every `order` registered by the customer has a status of `requested`. It will be changed to `pending` or `unpaid` only when the retailer has approved the request.<br>
> Whenever a `requested` is registered, the retailer must be notified.<br>
> Whenever the retailer accepts `requested`, it will be changed to `unpaid`<br>

# Statuses
we have 9 types of statuses:
* `requested`: order placed
* `Pending`: cost of order is paid but has no tracking number
* `fulfilled`: when tracking number is submitted 
* `delivered`: when the fulfilled order is announced delivered by retailer
* `request for return`
* `return approved`
* `return shipping`
* `returned`: only admin can change status to returned
* `rejected`: when the supplier reject an pending order

> status must be added dynamically to status list.<br>
> if we will have more statuses, we can divide them to status and substatus.<br>


* **requested:**<br>
   * Every order that is registered is placed in `unpaid` status Unless its paid by customer in the online shop, which sets the Paid(Paid/Unpaid) status to `paid`<br>
   * Any order with `unpaid` status must have the payment option.<br>
   * For payment, there must be a possibility of bulk payment.<br>
   * `Unpaid` orders are only available in the retailer's dashboard.<br>
   * If the order is paid (whether through IPG or wallet), the order will be changed to `pending` status.<br>
   * If the order is paid through our own IPG, its status will immediately change to `pending` .<br>
   * If the retailer chooses to pay from Wallet, after the cash is deducted from Wallet and added to the company account, the status of the order(s) will change to `pending` .<br>
   * Any order that changes its status from `unpaid` to `pending` will be entered into the supplier's dashboard, and before this, no order will be entered into the supplier's dashboard.<br>

* **Pending:**<br>
   * Orders in `pending` status will change their status only by adding the tracking code from the supplier.<br>
   * If tracking code is added to the `pending` order, its status will be changed to `fulfilled`.<br>
   * Orders to which the tracking code is added through csv, their status should be changed to `fulfilled`.<br>
   * Whenever an order changes from `pending` to `fulfilled`, notify the retailer.<br>

* **fulfilled**<br>

* **Delivered:**<br>
   * The retailer can change the status of the order that is `fulfilled` to `delivered` .<br>
   * When the status of the order changes to `delivered`, The cost of the order should go to the supplier's wallet.<br>
   * If the status of the order changes to `delivered`, the supplier must be notified.<br>
   * Unless the order is changed to `delivered`, the retailer cannot request a return.<br>

* **cancel:**<br>
   * If the order status is `unpaid`, only the retailer can change the order status to `canceled`.<br>


* **rejected:**<br>
   * If the status of the order is `pending`, only the supplier can change the status of the order to `rejected` by choosing the reason.<br>
   * If the order status changes from `pending` to `rejected`, the retailer must be notified.<br>
   * At the same time as the status of the order changes from `pending` to `rejected`, the cost of the order must be returned to the retailer's wallet and informed.<br>

* **Request for return:**<br>
   * Activating this status is only possible for the retailer.<br>
   * It is possible to activate this status only when the supplier has activated return.<br>
   * Only when the order status is `delivered`, the retailer can change the order status to `request for return` by selecting the reason.<br>
   * By changing the status to `request for return`, a notification will be sent to the supplier.<br>

* **Return approved:**<br>
   * Activating this status is only possible for the supplier.<br>
   * The supplier can change the order that is in `request for return` status to `return approved`.<br>
   * If the status is changed to `return approved`, the retailer must be notified to enter the tracking code.<br>

* **Return Shipping:**<br>
   * Activating this status is only possible for the retailer.<br>
   * The retailer can change the order that is in `return approved` status to `return shipping`.<br>
   * When the retailer enters the tracking code, the status of the order, which is `return approved`, will change to `return shipping`.<br>
   * By changing the status to `return shipping`, a notification will be sent to the supplier.<br>

* **Returned:**<br>
   * Activating this status is only possible for the supplier.<br>
   * The supplier can change the order that is in `Return Shipping` status to `returned`.<br>
   * Admin can return the cost of the order whose status has changed to `returned` to Wallet Retailer.<br>

Note: There is a column `Paid(Paid/Unpaid) Status` which shows if the order is paid or not (by customer or retailer)


![image](https://github.com/savvytechapp/product-docs/assets/154878236/1d901d56-a842-474f-bfe7-3cfb327f15fb)


![image](https://github.com/savvytechapp/product-docs/assets/154878236/1c058af8-76ac-4fe9-a397-f6f88f41d2cd)


![Dropshipping](https://github.com/savvytechapp/product-docs/assets/154878236/a6df598b-5172-403e-a302-fe1a49af9ceb)

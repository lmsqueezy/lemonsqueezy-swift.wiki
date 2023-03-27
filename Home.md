# Types

  - [LemonSqueezy](./LemonSqueezy)
  - [LemonSqueezyError](./LemonSqueezyError):
    The error types relating to Lemon Squeezy instances and methods.
  - [LemonSqueezyAPIDataAndIncluded](./LemonSqueezyAPIDataAndIncluded)
  - [LemonSqueezyAPIDataIncludedAndMeta](./LemonSqueezyAPIDataIncludedAndMeta)
  - [Meta](./Meta):
    An object containing pagination information for paginated requests
  - [Meta.Page](./Meta_Page)
  - [LemonSqueezyAPIError](./LemonSqueezyAPIError):
    An error returned from Lemon Squeezy API
  - [ErrorDetail](./ErrorDetail)
  - [Checkout](./Checkout)
  - [Checkout.APIResponse](./Checkout_APIResponse)
  - [Checkout.Attributes](./Checkout_Attributes):
    An object representing the resources data.
  - [Checkout.ProductOptions](./Checkout_ProductOptions)
  - [Checkout.CheckoutOptions](./Checkout_CheckoutOptions)
  - [Checkout.CheckoutData](./Checkout_CheckoutData)
  - [Checkout.CheckoutData.BillingAddress](./Checkout_CheckoutData_BillingAddress)
  - [Checkout.Included](./Checkout_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [Customer](./Customer)
  - [Customer.APIResponse](./Customer_APIResponse)
  - [Customer.Attributes](./Customer_Attributes):
    An object representing the resources data.
  - [Customer.Included](./Customer_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [Discount](./Discount)
  - [Discount.APIResponse](./Discount_APIResponse)
  - [Discount.Attributes](./Discount_Attributes):
    An object representing the resources data.
  - [Discount.Included](./Discount_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [DiscountRedemption](./DiscountRedemption)
  - [DiscountRedemption.APIResponse](./DiscountRedemption_APIResponse)
  - [DiscountRedemption.Attributes](./DiscountRedemption_Attributes):
    An object representing the resources data.
  - [DiscountRedemption.Included](./DiscountRedemption_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [File](./File)
  - [File.APIResponse](./File_APIResponse)
  - [File.Attributes](./File_Attributes):
    An object representing the resources data.
  - [File.Included](./File_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [ActivateLicense](./ActivateLicense)
  - [ActivateLicense.LicenseKey](./ActivateLicense_LicenseKey)
  - [ActivateLicense.Instance](./ActivateLicense_Instance)
  - [ActivateLicense.Meta](./ActivateLicense_Meta)
  - [ValidateLicense](./ValidateLicense)
  - [ValidateLicense.LicenseKey](./ValidateLicense_LicenseKey)
  - [ValidateLicense.Instance](./ValidateLicense_Instance)
  - [ValidateLicense.Meta](./ValidateLicense_Meta)
  - [DeactivateLicense](./DeactivateLicense)
  - [DeactivateLicense.LicenseKey](./DeactivateLicense_LicenseKey)
  - [DeactivateLicense.Meta](./DeactivateLicense_Meta)
  - [LicenseKey](./LicenseKey)
  - [LicenseKey.APIResponse](./LicenseKey_APIResponse)
  - [LicenseKey.Attributes](./LicenseKey_Attributes):
    An object representing the resources data.
  - [LicenseKey.Included](./LicenseKey_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [LicenseKeyInstance](./LicenseKeyInstance)
  - [LicenseKeyInstance.APIResponse](./LicenseKeyInstance_APIResponse)
  - [LicenseKeyInstance.Attributes](./LicenseKeyInstance_Attributes):
    An object representing the resources data.
  - [LicenseKeyInstance.Included](./LicenseKeyInstance_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [Order](./Order):
    In Lemon Squeezy, an [order](https://docs.lemonsqueezy.com/api/orders#the-order-object) is created when a customer purchases a product.
  - [Order.APIResponse](./Order_APIResponse)
  - [Order.Attributes](./Order_Attributes):
    An object representing the resources data.
  - [Order.FirstOrderItem](./Order_FirstOrderItem):
    An object containing first order item from the order.
  - [Order.Included](./Order_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [OrderItem](./OrderItem):
    In Lemon Squeezy, an order item represents a line item for an order that includes product, variant and price information.
    See [documentation](https://docs.lemonsqueezy.com/api/order-items)
  - [OrderItem.APIResponse](./OrderItem_APIResponse)
  - [OrderItem.Attributes](./OrderItem_Attributes):
    An object representing the resources data.
  - [OrderItem.Included](./OrderItem_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [Product](./Product):
    In Lemon Squeezy, products describe the digital goods you offer to your customers.
  - [Product.APIResponse](./Product_APIResponse)
  - [Product.Attributes](./Product_Attributes):
    An object representing the resources data.
  - [Product.Included](./Product_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [Store](./Store):
    Everything in Lemon Squeezy belongs to a store. Each store can have multiple products, orders, discounts etc. and is billed separately. You can create a new store via the [Lemon Squeezy Dashboard](https://app.lemonsqueezy.com/settings/store/new).
  - [Store.APIResponse](./Store_APIResponse)
  - [Store.Attributes](./Store_Attributes):
    An object representing the resources data.
  - [Store.Included](./Store_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [Subscription](./Subscription)
  - [Subscription.APIResponse](./Subscription_APIResponse)
  - [Subscription.Attributes](./Subscription_Attributes):
    An object representing the resources data.
  - [Subscription.Pause](./Subscription_Pause)
  - [Subscription.Urls](./Subscription_Urls)
  - [Subscription.Included](./Subscription_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [User](./User)
  - [User.APIResponse](./User_APIResponse)
  - [User.Attributes](./User_Attributes):
    An object representing the resources data.
  - [User.Included](./User_Included):
    Related resources that can be included in the same response by using the `include` query parameter.
  - [Variant](./Variant):
    In Lemon Squeezy, a product can have one or more variants. A variant represents a different option that is presented to the customer at checkout and has its own unique set of pricing options, files and license key settings.
  - [Variant.APIResponse](./Variant_APIResponse)
  - [Variant.Attributes](./Variant_Attributes):
    An object representing the resources data.
  - [Variant.Included](./Variant_Included):
    Related resources that can be included in the same response by using the `include` query parameter.

# Global Functions

  - [getCheckout(\_:​queryItems:​)](./getCheckout\(__queryItems_\)):
    Get a single checkout by ID.
  - [createCheckout(body:​)](./createCheckout\(body_\)):
    Create a checkout.
  - [getCheckouts(pageNumber:​pageSize:​queryItems:​)](./getCheckouts\(pageNumber_pageSize_queryItems_\)):
    Returns a list of checkouts.
  - [getCustomer(\_:​queryItems:​)](./getCustomer\(__queryItems_\)):
    Get a single customer by ID.
  - [getCustomers(pageNumber:​pageSize:​queryItems:​)](./getCustomers\(pageNumber_pageSize_queryItems_\)):
    Returns a list of customers.
  - [getDiscount(\_:​queryItems:​)](./getDiscount\(__queryItems_\)):
    Get a single discount by ID.
  - [getDiscounts(pageNumber:​pageSize:​queryItems:​)](./getDiscounts\(pageNumber_pageSize_queryItems_\)):
    Returns a list of discounts.
  - [getDiscountRedemption(\_:​queryItems:​)](./getDiscountRedemption\(__queryItems_\)):
    Get a single discount redemption by ID.
  - [getDiscountRedemptions(pageNumber:​pageSize:​queryItems:​)](./getDiscountRedemptions\(pageNumber_pageSize_queryItems_\)):
    Returns a list of discounts redemptions.
  - [getFile(\_:​queryItems:​)](./getFile\(__queryItems_\)):
    Get a single file by ID.
  - [getFiles(pageNumber:​pageSize:​queryItems:​)](./getFiles\(pageNumber_pageSize_queryItems_\)):
    Returns a list of files.
  - [activateLicense(licenseKey:​instanceName:​)](./activateLicense\(licenseKey_instanceName_\))
  - [validateLicense(licenseKey:​instanceId:​)](./validateLicense\(licenseKey_instanceId_\))
  - [deactivateLicense(licenseKey:​instanceId:​)](./deactivateLicense\(licenseKey_instanceId_\))
  - [getLicenseKey(\_:​queryItems:​)](./getLicenseKey\(__queryItems_\)):
    Get a single license key by ID.
  - [getLicenseKeys(pageNumber:​pageSize:​queryItems:​)](./getLicenseKeys\(pageNumber_pageSize_queryItems_\)):
    Returns a list of license keys.
  - [getLicenseKeyInstance(\_:​queryItems:​)](./getLicenseKeyInstance\(__queryItems_\)):
    Get a single license key instance by ID.
  - [getLicenseKeyInstances(pageNumber:​pageSize:​queryItems:​)](./getLicenseKeyInstances\(pageNumber_pageSize_queryItems_\)):
    Returns a list of license key instances.
  - [getOrder(\_:​queryItems:​)](./getOrder\(__queryItems_\)):
    Get a single order by ID.
  - [getOrders(pageNumber:​pageSize:​queryItems:​)](./getOrders\(pageNumber_pageSize_queryItems_\)):
    Returns a list of orders.
  - [getOrderItem(\_:​queryItems:​)](./getOrderItem\(__queryItems_\)):
    Get a single order item by ID.
  - [getOrderItems(pageNumber:​pageSize:​queryItems:​)](./getOrderItems\(pageNumber_pageSize_queryItems_\)):
    Returns a list of order items.
  - [getProduct(\_:​queryItems:​)](./getProduct\(__queryItems_\)):
    Get a single product by ID.
  - [getProducts(pageNumber:​pageSize:​queryItems:​)](./getProducts\(pageNumber_pageSize_queryItems_\)):
    Returns a list of products.
  - [getStores(pageNumber:​pageSize:​queryItems:​)](./getStores\(pageNumber_pageSize_queryItems_\)):
    Returns a list of stores.
  - [getStore(\_:​queryItems:​)](./getStore\(__queryItems_\)):
    Return a single store.
    Equivalent to `GET /v1/stores/:id`
  - [getSubscription(\_:​queryItems:​)](./getSubscription\(__queryItems_\)):
    Get a single subscription by ID.
  - [updateSubscription(\_:​body:​)](./updateSubscription\(__body_\))
  - [cancelSubscription(\_:​)](./cancelSubscription\(__\))
  - [getSubscriptions(pageNumber:​pageSize:​queryItems:​)](./getSubscriptions\(pageNumber_pageSize_queryItems_\)):
    Returns a list of subscriptions.
  - [getMe()](./getMe\(\)):
    Return information about the currently-authenticated user.
  - [getVariant(\_:​queryItems:​)](./getVariant\(__queryItems_\)):
    Get a single variant by ID.
  - [getVariants(pageNumber:​pageSize:​queryItems:​)](./getVariants\(pageNumber_pageSize_queryItems_\)):
    Returns a list of variants.

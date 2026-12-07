# Widgets

Citybreak Online comes with a set of standard widgets.  
These are JavaScript widgets that are easy to integrate with just a few lines of code.

All widgets use a script tag that is loaded asynchronously.  
Example script:

```html
<script async type="text/javascript" src="//[online-host]/[culture]/..."></script>
```

You also need a `div` tag to indicate where the widget will be inserted on the page.  
Example `div`:

```html
<div id="[id needed for widget]"></div>
```

See the example for the specific widget you need below.

**FYI:**
- **Do not** load widget scripts on your template page—this may affect booking controls and create potential conflicts.
- **Never** override the widget CSS manually, as the styling is controlled by the implementation.
- Need to test widgets in a CMS test environment? Ensure the domain is properly set up in the CMS and test CB Online to avoid potential CORS issues.  
  _(If you want to use custom CSS, it should be loaded using the `css` parameter and a URL pointing to your hosted stylesheet.)_

**Token widgets and URL parameters:**  
The parameters listed for a token based widget are part of the token's configuration, set when our support team creates the token. If the token was created with overrides allowed, you can also set those parameters on the widget script URL, for example:

```html
<script async type="text/javascript" src="//[online-host]/[culture]/widget?token=[Unique Token ID]&cbisProductId=123456"></script>
```

### Widget Types

- [Search Forms Widgets](#Searchforms)
- [Product Booking & Package Search Widgets](#product_package)
- [Traveller Rating / Guest Reviews Widget](#traveller_rating)
- [Basket Widget](#Basket)
- [Booking Events](#booking_events)

## <a id="Searchforms"></a> Searchform widgets 

Searchform widgets are used if you need a multi-product or a transport searchform in your CMS.

### Accommodation searchform widget

Use for multi-property accommodation search. 

Documentation will be updated with a new widget version in the near future.


### Todo searchform widget
```html
Todo searchform example:
<script async type="text/javascript" src="//[online-host]/[culture]//widget?token=[Unique Token ID]"></script>

<div id="[Unique Token ID]"></div>
```
Used for filtering products in a Todo product list. Please contact our support team, and we’ll provide the necessary widget.

*What is a Token?* A token provides the necessary parameters to control the widget. Please see the notes below.

**Note:**  
- A token is linked to a single online store.  
- Each token is unique and should only be added once per view.  
- A token is associated with a specific widget type.

--

### Ferry searchform widget
```html
Ferry searchform example:
<script async type="text/javascript" src="//[online-host]/[culture]//widget?token=[Unique Token ID]"></script>

<div id="[Unique Token ID]"></div>
```
Used for Ferry search. Please contact our support team, and we’ll provide the necessary widget.

*What is a Token?* A token provides the necessary parameters to control the widget. Please see the notes below.

**Note:**  
- A token is linked to a single online store.  
- Each token is unique and should only be added once per view.  
- A token is associated with a specific widget type.

--

## <a id="product_package"></a> Product booking & Package widgets

### Todo group booking widget
```html
Todo group booking widget example:
<script async type="text/javascript" src="//[online-host]/[culture]//widget?token=[Unique Token ID]"></script>

<div id="[Unique Token ID]"></div>
```
Used for Todo product groups when you want to load the list of child products in a list widget.

For the Todo group booking widget, contact our support team and we’ll provide the widget(s) needed.

*What is a Token?* A token provides the needed parameters to control the widget.

**Note:**  
- A token is linked to a single online store.  
- Each token is unique and should only be added once per view.  
- A token is associated with a specific widget type.

| Parameter         | Type | Example Value | Description                                                                 |
|------------------|------|----------------|-----------------------------------------------------------------------------|
| cbisProductId     | Int  | 123456         | CBIS product ID; must be the parent product of the Todo product group.      |

--

### Activity booking widget

Used for activity & merchandise products
_Note: Not for iTicket Bookingflow products Or iTicket Activity Transport products._

```html
Activity booking widget example:
<script async type="text/javascript" src="//[online-host]/[culture]//widget?token=[Unique Token ID]"></script>

<div id="[Unique Token ID]"></div>
```
Used for activity & merchandise products
_Note: Not for iTicket Bookingflow products Or iTicket Activity Transport products._

For the Todo group booking widget, contact our support team and we’ll provide the widget(s) needed.

*What is a Token?* A token provides the needed parameters to control the widget.

**Note:**  
- A token is linked to a single online store.  
- Each token is unique and should only be added once per view.  
- A token is associated with a specific widget type.

| Parameter         | Type | Example Value | Description                                                                 |
|------------------|------|----------------|-----------------------------------------------------------------------------|
| cbisProductId     | Int  | 123456         | CBIS product ID; must be the parent product of the Todo product group.      |
| promotionCode         | String | MyPromoCode    | Promo code to load with the widget as active.                               |
| enablePromocode       | Bool   | true / false   | Show promo code field. Defaults to false if parameter is not added.  |  
| proceedToBasket       | Bool   | true / false   | Proceed to basket (checkout) or stay on the widget page.   | 


--

### iTicket Activity Transport booking widget
```html
iTicket Activity Transport example:
<div id="citybreak_activity_transport_searchform_widget"></div>

<script async type="text/javascript" src="//[online-host]/[culture]/activitytransportwidget/searchform?cbisProductId=[ID]"></script>
```
Use for iTicket transport products that is not migrated to iTicket Bookingflow.

| Parameter             | Type   | Example Value | Description                                                                                   |
|----------------------|--------|----------------|-----------------------------------------------------------------------------------------------|
| cbisProductId         | Int    | 123456         | CBIS product ID; specifies the product to display.                                             |
| proceedToBasket       | Bool   | true / false   | Proceed to basket (checkout) or stay on the widget page.                                      |
| css                   |        | [url]          | Add the absolute URL to your custom-hosted CSS.                                               |
| preferredDate         | Date   | 2023-06-11     | Set the initially selected date. If unavailable, fallback behavior applies.                   |
| preferredDeparture    | Date   | 2023-06-11     | ID of the initially selected departure location.                                              |
| preferredArrival      | Date   | 2023-07-01     | ID of the initially selected arrival location.                                                |
| enablePromocode       | Bool   | true / false   | Show promo code field. Defaults to false if parameter is not added.                           |
| tripType              | String | oneway / roundtrip | Set selected trip type on load. Only works if product supports this option.              |

--

### iTicket Bookingflow booking widget
```html
iTicket BookingFlow widgets example:
<script async type="text/javascript" src="//[online-host]/[culture]//widget?token=[Unique Token ID]"></script>

<div id="[Unique Token ID]"></div>
```
For iTicket BookingFlow widgets, contact our support team and we’ll provide the widget(s) needed.

*What is a Token?* A token provides the needed parameters to control the widget.

**Note:**  
- A token is linked to a single online store.  
- Each token is unique and should only be added once per view.  
- A token is associated with a specific widget type.

| Parameter             | Type   | Example Value | Description                                                                 |
|----------------------|--------|----------------|-----------------------------------------------------------------------------|
| cbisProductId         | Int    | 123456         | CBIS product ID to display in the widget.                                   |
| startDateISO          | Date   | 2024-12-24     | Default initially selected date in the widget.                              |
| startTimeISO          | String   | 12:30     | Filter tour start time on the selected date: Only display tours after added time                           |
| promotionCode         | String | MyPromoCode    | Promo code to load with the widget as active.                               |
| proceedToBasket       | Bool   | true / false   | Proceed to basket (checkout) or stay on the widget page.                    |
| referenceCurrency     | String | USD            | Use ISO format to set reference currency.                                   |
| display               | String | button         | Display type: standard, collapsed, or button (lowercase).                   |

--

### Accommodation product widget

Use for Single propertys, singls rooms or accommodation supplier packages search and book.

Documentation will be updated with a new widget version in the near future.

--

### Dynamic packages widget
```html
Dynamic package example:
<script async type="text/javascript" src="//[online-host]/[culture]//widget?token=[Unique Token ID]"></script>

<div id="[Unique Token ID]"></div>
```
For Dynamic packages widgets, contact our support team to obtain the necessary widget(s).

*What is a Token?* A token provides the parameters needed to control the widget.

**Note:**  
- A token is linked to a single online store.  
- Each token is unique and should only be added once per view.  
- A token is associated with a specific widget type.

| Parameter       | Type | Example Value | Description                                                                 |
|-----------------|------|----------------|-----------------------------------------------------------------------------|
| cbisProductId   | Int  | 123456         | CBIS product ID for the package to display.                                 |

--

## <a id="traveller_rating"></a> Traveller rating / GuestReviews widget

### Traveller rating / GuestReviews widget
```html
Traveller rating / GuestReviews example:
<script async type="text/javascript" src="//[online-host]/[culture]//widget?token=[Unique Token ID]"></script>

<div id="[Unique Token ID]"></div>
```
For Traveller rating / GuestReviews widgets, contact our support team to obtain the necessary widget(s).

*What is a Token?* A token provides the parameters needed to control the widget.

**Note:**  
- A token is linked to a single online store.  
- Each token is unique and should only be added once per view.  
- A token is associated with a specific widget type.

| Parameter       | Type   | Example Value | Description                                                            |
|-----------------|--------|----------------|------------------------------------------------------------------------|
| cbisProductId   | Int    | 123456         | CBIS product ID to display in the widget.                              |
| display         | String | button         | Display type: 'button' (default) or 'standard'.                         |

--

## <a id="Basket"></a> Basket widget
```html
Basket example if anchor:
<a id="citybreak_basket_widget_display" href="javascript:void(0);"></a>
<div id="citybreak_basket_widget_summary"></div>

<script async type="text/javascript" src="//[online-host]/[culture]/basketwidget/widget"></script>
```

```html
Basket example if span:
<span id="citybreak_basket_widget_display" tabindex="0"></span>
<div id="citybreak_basket_widget_summary"></div>

<script async type="text/javascript" src="//[online-host]/[culture]/basketwidget/widget"></script>
```
Used to include a shopping cart in your CMS or template page

The basket widget can be used both within and outside the Citybreak Online template page.  
When used within the template, the `<script>` tag must be omitted.

**FYI:**  
The collapsed widget div `<div id="citybreak_basket_widget_summary"></div>` is **not styled** by the Citybreak system.

_Note: `citybreak_basket_widget_display` is an optional trigger._

--

## <a id="booking_events"></a> Booking events

Citybreak Online publishes an event whenever something is booked in a widget, so your CMS page can react to it - for example to refresh your own basket indicator, or to pass the booking on to another system.

These are **not** DOM events. They are published on the [Broadcast Channel API](https://developer.mozilla.org/en-US/docs/Web/API/Broadcast_Channel_API), on a channel named after the guide and language:

``
cb-[guide id]-[language]-[culture]
``

- **guide id**: the numeric id of the guide, as in the guide's widget URLs (`//[online-host]/123456789/en/en-GB/...`).
- **language** and **culture**: the language and culture the widgets are loaded for, as in the same URLs. The culture is written with a lowercase language and an uppercase region (`en-GB`, `en-US`), even if the URL uses lowercase. When the URL has only one code, use it for both.

| Widgets loaded from | Channel name |
|---------------------------------------------|----------------------------|
| `//[online-host]/123456789/en/en-GB/...`     | `cb-123456789-en-en-GB`    |
| `//[online-host]/123456789/en/en-us/...`     | `cb-123456789-en-en-US`    |
| `//[online-host]/123456789/sv/...`           | `cb-123456789-sv-sv`       |

If the guide runs on its own domain and the URLs don't show these values, read the name from the page instead: once the basket widget has loaded, it carries the channel name in its `broadcast-channel` attribute.

Subscribe to the channel:

```html
Booking events example:

<script type="text/javascript">
     var channel = new BroadcastChannel('cb-123456789-en-en-GB');
     // or, once the basket widget has loaded:
     // var channel = new BroadcastChannel(document.querySelector('basket-widget').getAttribute('broadcast-channel'));

     channel.onmessage = function (message) {
         if (message.data.key === 'cb-basket-update') {
             // the basket changed: read it again
         }
     };
</script>
```

Every message is an object with a `key` (the event name) and a `data` object.

| Event             | Data              | Description                                                              |
|-------------------|-------------------|--------------------------------------------------------------------------|
| cb-basket-update  |                   | The basket changed - a product was added or removed. Sent by every booking widget, including the booking flow widget. No data. |
| cb-booked         | addedIdInBasket   | A product was booked in a product widget and added to the basket. The booking flow widget sends only cb-basket-update. |

**FYI:**
- The channel name is the same for every visitor of a guide and language.
- If a guide moves to a new version of Citybreak Online, its channel name can change. The basket widget's `broadcast-channel` attribute always has the current name.
- Earlier versions of this page used the session key from the [session API](https://visit.github.io/citybreak-online-doc/#session-api) as the channel name. Widgets no longer publish on that channel.
- The Broadcast Channel API is same-origin only. Widgets publish their events in your page, so your page receives them whichever domain the guide is on. Events from the guide's own pages reach only listeners on the guide's domain.

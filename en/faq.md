# Navlungo Global API: Frequently Asked Questions

> 🇹🇷 [Türkçe](../faq.md)

The most common questions about the Store API and the Shipping API. For the full list of fields, see the [Store API](./store-api/README.md) and [Shipping API](./shipping-api/README.md) docs.

- **Getting started:** [1](#s1) · [2](#s2) · [3](#s3) · [4](#s4) · [5](#s5)
- **Tokens and permissions:** [6](#s6) · [7](#s7)
- **Quotes and prices:** [8](#s8) · [9](#s9) · [10](#s10) · [11](#s11) · [12](#s12) · [13](#s13)
- **Customs and taxes:** [14](#s14) · [15](#s15) · [16](#s16) · [17](#s17) · [18](#s18)
- **Shipment data:** [19](#s19) · [20](#s20) · [21](#s21) · [22](#s22)
- **Labels and tracking:** [23](#s23) · [24](#s24) · [25](#s25) · [26](#s26)
- **After the shipment is created:** [27](#s27) · [28](#s28) · [29](#s29) · [30](#s30) · [31](#s31) · [32](#s32)

## Getting started

<a name="s1"></a>
### 1. Should I use the Store API or the Shipping API?

| Need | API | Authorization |
|---|---|---|
| Create all shipments from your own single account, server to server | Shipping API | `client_credentials` |
| Let your customers connect their own Navlungo accounts to your platform | Store API | `authorization_code` + PKCE |

A Store API client cannot get a `client_credentials` token.

<a name="s2"></a>
### 2. How do I start in the test environment?

1. Open a new account in QA: `https://qa.navlungo.com` for the Store API, `https://ship-qa.navlungo.com` for the Shipping API. Your production account does not work in QA.
2. Send Navlungo the email address you registered with. Verification messages may not arrive in QA; we verify your account for you.
3. If you use the Store API, also send your callback (redirect) URL. For testing it can be an address such as `http://localhost:8000/callback`. The Shipping API does not need a redirect URL.
4. Navlungo sends you the client credentials. The `client_secret` is shared only once, so store it securely.

QA is closed on weeknights and at weekends.

<a name="s3"></a>
### 3. How do I go live?

1. Complete the flow in QA. Store API: token, store, quote, `ship`. Shipping API: token, `rates`, `shipments`.
2. Complete email, phone and identity verification on your production account.
3. Send us the email address of your production account and, for the Store API, your production redirect URL. Production credentials are separate from QA.
4. Change the hosts; the endpoint paths stay the same.

| | QA | Production |
|---|---|---|
| API | `api-qa.navlungo.com` | `api.navlungo.com` |
| Store API consent screen | `qa.navlungo.com/authorize` | `navlungo.com/authorize` |
| Shipping API token | `identity-qa.navlungo.com` | `identity.navlungo.com` |

Stores in QA are not moved to production; you need to create them again. The carrier label step is not required to go live.

<a name="s4"></a>
### 4. How should I set up multiple sellers or origin addresses?

- **Shipping API:** You send the sender address in every `rates` request. No store is needed.
- **Store API, sellers have their own accounts:** Each seller goes through the consent screen. You store a separate refresh token for each one.
- **Store API, sellers have no account:** Create a separate store in your own account for each seller or origin address, and map each `storeId` to your own records.

Prices come from the price list of the account the store belongs to.

<a name="s5"></a>
### 5. Can I change my redirect URL?

Yes. Send us the new address and the environment (QA or production); you keep the same `client_id` and `client_secret`. There is no `redirect_uri` parameter in the request; the redirect goes to the registered address. Parameters you add to the authorize request, such as `state`, are returned to your callback address.

## Tokens and permissions

<a name="s6"></a>
### 6. Why do I get an error when requesting a token?

**Store API**
- `code_challenge` is the standard base64 (not base64url) form of the SHA-256 hash of `code_verifier`. Send the unhashed `code_verifier` in the token request.
- Send the request as `application/x-www-form-urlencoded`. `client_id` and `client_secret` must be in the form body, not in a Basic header.
- The message "Giriş bilgileri hatalı veya eksik" means that the code is wrong, expired or already used, or that `code_verifier` does not match. The code is single-use and short-lived.

**Shipping API**
- `invalid_client`: `client_id` or `client_secret` is wrong.
- `invalid_scope`: the scope you requested is not defined for your client.
- `401 Authentication/InvalidScope`: the token does not have the scope of this endpoint.
- `401 Authentication/InvalidClaim`: your client does not have the required permission.

QA credentials do not work in production, and production credentials do not work in QA.

<a name="s7"></a>
### 7. How long is a token valid, and how do I renew it?

- **Shipping API:** 3600 seconds. There is no refresh token; when it expires, get a new token with the same request.
- **Store API:** The lifetime is in the `expires_in` field of the response. Store the refresh token you get with the `offline_access` scope and renew with `grant_type=refresh_token`.

If a renewal request ends in a 5xx or a timeout, try again. If you repeatedly get a 400, ask the user to connect again.

A permission added later to your Shipping API client only applies to newly issued tokens.

## Quotes and prices

<a name="s8"></a>
### 8. Can I create a shipment without a quote? How do I choose the carrier?

No, every shipment starts with a quote. You choose the carrier by selecting the quote you want: `quoteReference` in the Store API, `rateId` in the Shipping API. There is no carrier filter in the request; filter out the carriers you do not want from the response.

<a name="s9"></a>
### 9. How long is a quote valid? Am I charged if I do not use it?

- Quotes have no fixed validity period. The quote is validated again when the shipment is created. If it is no longer valid, you need a new quote (`rateselectionfailed.error` in the Shipping API).
- Getting quotes is free. Each quote request creates a record in your account. You do not need to cancel the records you do not use.
- The shipping fee is paid after the package is measured and approved at our warehouse. You are not charged for a shipment you void before it arrives at the warehouse.

<a name="s10"></a>
### 10. How do I calculate the total price to show my customer?

Total = shipping price + services with `isRequired: true` + services you select.

| | Shipping price | Additional service price |
|---|---|---|
| Store API | `quotes[].price` | `additionalServices[].priceAmount` |
| Shipping API | `rates[].price` | `services[].price` |

No additional service, DDP included, is part of the shipping price. In the Shipping API, the total is returned in `totalPrice` after the shipment is created.

To show live prices on a checkout page you can use `POST api/shipping/v1/rates`.

<a name="s11"></a>
### 11. Can I get a price with only the country and weight?

No. The receiver address, package and product details are required. In the Shipping API you also send the sender address.

<a name="s12"></a>
### 12. Why is the price different from the panel, from what I expected or from the first quote?

- **QA:** Test prices are not real. Compare prices in production.
- **Volumetric weight:** The higher of the actual weight and the volumetric weight (length × width × height / 5000, in cm) is used. The divisor is different for some services.
- **Panel:** The panel may add discounts your account currently qualifies for. The "Hızlı Fiyat Hesapla" (quick price) screen does not apply shipment-specific restrictions.
- **Later changes:** The price can change if the warehouse measurement is different, if customs reassesses the shipment, or if the shipment is changed.

You can read the current price with `GET api/shipments/v1/{reference}` in the Store API and `GET api/shipping/v1/shipments?reference=` in the Shipping API.

<a name="s13"></a>
### 13. Why is the carrier quote I expect missing?

Quotes depend on your account's price lists and on the shipment itself, so two accounts can get different results.

**THY/Widect has extra rules in the EU:**
- If the shipping price plus the goods value is below 150 EUR, an IOSS number is required ([16](#s16)).
- If that total is 150 EUR or more, THY Eco Express is not offered, even with an IOSS number.
- If the goods value is below 5 EUR, no quote is returned.

IOSS is not required for countries outside the EU. If the shipment meets these rules and the quote is still missing, send us the `searchId`.

## Customs and taxes

<a name="s14"></a>
### 14. How do I select additional services? What is the "required but not selected" error?

Send the code of **every** service returned with `isRequired: true`, in lowercase and exactly as returned. The field is `selectedAdditionalServices` in the Store API and `selectedServices` in the Shipping API.

```json
{
  "searchId": "<searchId>",
  "quoteReference": "<quoteReference>",
  "selectedAdditionalServices": ["customs-tax-duty", "customs-handling-fee"]
}
```

This is an example for the Store API. Do not use a fixed list; read the codes from the quote response every time.

| Code | Description |
|---|---|
| `ddp` | The sender pays the destination taxes |
| `customs-tax-duty` | EU additional customs duty |
| `customs-handling-fee` | EU customs handling fee |
| `insurance` | Insurance |
| `atr` | ATR certificate |

- If a required service is missing, the shipment is not created. In some cases the Store API only returns `quoteselectionfailed.error`; check the required services first.
- If you select a service that is not in the quote, it is not added to the shipment and no error is returned.

<a name="s15"></a>
### 15. What does DDP cover, and when is it required?

With DDP, the sender pays the customs duty and VAT of the destination country. Without DDP, the shipment goes out as DDU and the receiver is asked to pay the taxes.

- **US:** DDP is usually required.
- **EU:** DDP is offered on UPS and FedEx quotes. It is required if there is an IOSS number and the goods value is below 150 EUR. With IOSS, VAT is considered collected at the sale and is not added to the DDP amount.
- **Other countries:** The quote response shows whether DDP is offered and whether it is required.

In the EU, `customs-tax-duty` and `customs-handling-fee` are not part of DDP. They are separate lines:

| Code | When it is added | How it is calculated |
|---|---|---|
| `customs-tax-duty` | Non-document shipments with a goods value below 150 EUR; UPS, FedEx, PTT and THY/Widect (except B2B) | For each distinct HS code + country of origin pair |
| `customs-handling-fee` | EU shipments, whatever the goods value (except Widect B2B) | For each distinct HS code |

The current amounts are returned in the quote response.

<a name="s16"></a>
### 16. How do I send my IOSS number?

- **Store API:** Save the number on the store: `POST /stores/v2/{id}/ioss`, `iossNumber` field (`IM` + 10 characters). An IOSS number sent in the order is not used for the quote. Use separate stores for separate numbers. A number cannot be added to eBay, Etsy and Wish stores.
- **Shipping API:** Use the `iossNumber` field in the `rates` request.

The number only affects later shipments; get a new quote after saving it.

<a name="s17"></a>
### 17. Which HS code should I send?

- **US:** A 10-digit US HTS code. It must match a code in the US tariff list exactly. You can search on [hts.usitc.gov](https://hts.usitc.gov/) or on the [Navlungo calculator page](https://navlungo.com/amerika-gumruk-vergisi-hesaplama).
- **Other countries:** A 12-digit Turkish GTIP code.
- **Documents:** `4819.60.00.00` for the US, `481960` for other countries.

You can send product codes with or without dots.

Error codes: `Store/OrderInsertion/InvalidHsCode` in the Store API, `createshipment.invalidgtipcodesareexist.error` in the Shipping API.

<a name="s18"></a>
### 18. How do I send the country of origin and other tax numbers?

- **Origin, Shipping API:** The `originCountry` field on each product (e.g. `"TR"`).
- **Origin, Store API:** There is no origin field on the product; the country of the store address is used. If your products have a different origin, use the Shipping API.
- **UK VAT, Norwegian VOEC and Swiss tax numbers:** There is currently no separate field.

## Shipment data

<a name="s19"></a>
### 19. How do I fix address errors?

- `state`: For the US, Canada and Australia, send the state **code** (`"NY"`, not `"New York"`). Do not send it for other countries.
- `city`: The city the place belongs to, not a neighbourhood or suburb.
- `firstLine`: 10–30 characters. Put the rest in `secondLine` and `thirdLine` (up to 30 characters each).
- Send the postal code in the country's own format (e.g. `PE28 4GH`).
- For Turkey, spell city and town names as in [the list](./store-api/city-town.md).
- Senders in Turkey: an 11-digit TCKN for individuals, a 10-digit VKN for companies.
- `phoneCode`: Must start with `+` (`"+90"`). The `Value is invalid for Field: 'code'` error comes from this field; check it in every address.
- In the Shipping API the receiver phone is optional; if you send it, `phoneCode` is also required.

If the sender and receiver are in the same country you get `shipment.fromanddestinationcountrycannotbesame.error`. Your client needs the `can_create_domestic_shipments` permission for these shipments.

<a name="s20"></a>
### 20. What are the rules for packages, documents and shipment types?

- **Product description:** At least 15 characters and at least 3 words. Up to 500 characters in the Shipping API; in the Store API we recommend staying within 105 characters.
- **`document`:** One package, up to 0.25 kg, one product, `quantity: 1`, `unitPrice: 1`.
- **`envelope`:** Up to 3 kg per package.
- **`box`:** Dimensions are required.
- A shipment can have one package type and up to 50 packages. There is no package type for sacks.
- **`shipmentType`:** `sales`, `sample`, `gift`, `micro-export`. Create formal export (beyannameli ihracat) shipments in the panel.
- **Currency:** `EUR`, `USD`, `TRY`, `GBP`, `CAD`, `SAR`. This field is for the declared value of the product; the quote currency comes from your account's price list.

<a name="s21"></a>
### 21. Can I create another order with the same `orderReference`?

No, use a unique value for every order. Instead of short numbers such as `1001`, add a prefix specific to your company (e.g. `FIRMA-1001`). If you reuse a reference whose quote has already been selected, you get `Store/OrderInsertion/OrderAlreadyExists`.

If you have also connected your shop to Navlungo, do not send the same order from both the API and the panel; this creates two separate shipments.

<a name="s22"></a>
### 22. Who appears as the sender on the waybill?

| | Sender address | Invoice address |
|---|---|---|
| Store API | `storeAddress` | `invoiceAddress` |
| Shipping API | `senderShippingAddress` | `senderInvoiceAddress` |

The Navlungo invoice is issued to the invoice address. The name on the waybill depends on the carrier: UPS and FedEx use the sender address, DHL uses the invoice address, and THY/Widect shows Navlungo as the sender.

## Labels and tracking

<a name="s23"></a>
### 23. Which label should I put on the package?

You do not need a carrier label to send a package to our warehouse. You create the warehouse barcode yourself:

1. Take the values from the response that creates the shipment: `cargoLabels` in the Store API, `packageLabels` in the Shipping API (e.g. `"458213-1"`, `"458213-2"`).
2. Print a label with a **Code128** barcode for each value.
3. Put each label on its own package.

The design is up to you, but the barcode must be readable. There is no endpoint that returns a ready-made PDF.

<a name="s24"></a>
### 24. Why can I not create or download the carrier label?

These operations need separate permissions, which are off by default. Contact us to request them.

| | Creating the label | Downloading the label file |
|---|---|---|
| Store API | Early tracking permission on the user account | Label download permission on the user account |
| Shipping API | `can_create_labels` | `can_download_labels` |

In the Store API, permissions are given to each seller's Navlungo account, not to the client.

| Error | What to do |
|---|---|
| `shipperdoesnothaveearlytrackingpermission.error` | The account has no early tracking permission. Once it is granted, you can retry with the same token. |
| `userdoesnothavepermissiontodownloadlabel.error` | The account has no label download permission. Once it is granted, get a new token. |
| `earlytrackingnotenabled.earlytrackingnotenabled.error` | The quote you selected does not include early tracking. The label is created at the warehouse; if you need it earlier, create a new shipment with another quote. |
| `shipmentservicetypeisnotallowedforearlytracking.error` | The `navlungo-bundle` service has no early label. |
| `earlytrackingserviceerrors.invalidintegrationorshipment.error` | The carrier or region does not support early labels. |
| `lastmilefailure.error` | The carrier rejected the request. Check the address and phone number. |
| `record.already.exists` (Store API) | The shipment already has a carrier number. Do not retry; read the number from the tracking response. |
| `ratenotselected.error` (Shipping API) | Select a rate with `createShipment` first. |

In the Shipping API, if the label already exists, the existing values are returned with `created: false`. No label file is returned for PTT shipments.

<a name="s25"></a>
### 25. Why do I see NVL… instead of the carrier's tracking number?

A number that starts with `NVL` is the Navlungo tracking number. The carrier's number is in the `lastMileTrackingNumber` field and needs a separate permission (`can_access_last_mile_tracking` in the Shipping API).

- The number is assigned when the carrier label is created: either at the warehouse or when you create the label in advance.
- Without the permission, the field is not in the Shipping API response. In the Store API label response, the same field may contain the NVL number.
- If the permission has just been granted, get a new token.

<a name="s26"></a>
### 26. How do I track shipments? Are there webhooks?

There are no webhooks; query the status at regular intervals.

| | Details | Tracking events |
|---|---|---|
| Store API | `GET api/shipments/v1/{reference}` | `GET api/shipments/v1/{reference}/tracking` |
| Shipping API | `GET api/shipping/v1/shipments?reference=` | `GET api/shipping/v1/shipments/{reference}/tracking` |

- `reference` is the Navlungo shipment number. In the Store API it is the `shipmentReference` value in the `ship` response. To get it from an NVL number, remove `NVL` and the leading zeros: `NVL000000458213` → `458213`.
- `checkpoints` are ordered from newest to oldest. Ignore spaces and letter case when comparing statuses (`In Transit` = `InTransit`).
- Right after a quote is selected you may get `trackingnotfound.error`; try again shortly.
- The Shipping API can also read shipments you create in the panel.
- Listing by date range, searching by carrier number and tracking parcels sent outside Navlungo are not available.
- The Shipping API has no field for an order number or note. Map your own order number to `reference` and store it.

## After the shipment is created

<a name="s27"></a>
### 27. Can I void or change a shipment?

- **Void:** Possible until the package arrives at the warehouse. Store API: `POST api/shipments/v1/{shipmentId}/void`. Shipping API: `POST api/shipping/v1/shipments/{reference}/void`.
- **Carrier label:** After voiding, do not use a label you received earlier. Cancellation of the carrier's own record is not guaranteed for every carrier.
- **Changes:** There is no endpoint that changes details such as the address. If the package has not arrived at the warehouse, you can void the shipment and create it again, or contact us.

<a name="s28"></a>
### 28. Can I request a courier pickup through the API?

Yes. Creating a shipment does not call the courier automatically; a separate request is needed.

| | Endpoint | Shipment field |
|---|---|---|
| [Shipping API](./shipping-api/pickup.md#createPickup) | `POST api/shipping/v1/pickups` | `shipmentReferences` |
| [Store API](./store-api/pickup.md#createPickup) | `POST api/shipments/v1/pickups` | `shipmentIds` |

- **Scope:** In the Shipping API, creating and cancelling need `shipping_pickups_write`, and listing needs `shipping_pickups_read`. The Store API needs no extra scope.
- **Shipments:** One request can have at most 50 shipments. Their rates must be selected, and they must not be voided, already at the warehouse or part of another request.
- **Day and time:** Pickups take place between 10:00 and 15:00. Sundays, [public holidays](./shipping-api/pickup.md#overview) and past dates cannot be selected. A same-day request must be made before 09:00 Turkey time.
- **`pickupDate`:** Do not send a time zone offset. `2026-11-10T00:00:00+03:00` is treated as the day before (9 November); send `10.11.2026 00:00`.
- **Address:** It must be in an area where pickup is available. Some cities have a minimum weight or shipment count.

<a name="s29"></a>
### 29. How do I upload documents such as invoices?

1. Send the document request: `POST api/shipments/v1/{shipmentId}/documents` in the Store API, `POST api/shipping/v1/shipments/{reference}/documents` in the Shipping API.
2. Upload the file to the returned address **within 5 minutes**. In the Shipping API, use `PUT` and send the `contentType` value from the response as the `Content-Type` header.

An e-Archive invoice needs a 16-character invoice number and a date. You can also upload documents before the package arrives at the warehouse. Document types are in the [value lists](./shipping-api/README.md#valueLists).

<a name="s30"></a>
### 30. Can I download the ETGB or the proforma through the API?

- **ETGB:** Yes, for delivered shipments, with the `etgb/download-url` endpoint. In the Shipping API the link is valid for 2 minutes. Sometimes only `etgbNumber` is returned.
- **Proforma:** No. The proforma is prepared from the product details you send.

<a name="s31"></a>
### 31. Can I create a return label through the API?

In the Store API, yes, if all of the conditions below are met: [`POST api/shipments/v1/{shipmentId}/return-label`](./store-api/shipment.md#createReturnLabel)

- The shipment went to Germany, the Netherlands, Belgium or Austria.
- The carrier is THY/Widect.
- The account has the return label permission.

The Shipping API has no return endpoint. In other cases, contact us with the shipment number.

<a name="s32"></a>
### 32. What are the rate limits?

When a limit is exceeded, `429` and `too.many.requests` are returned.

| Operation | Shipping API (10 s) | Store API |
|---|---|---|
| Quote | 10 | |
| Create shipment | 5 | |
| Shipment details | 20 | 20 / 10 s |
| Tracking | 20 | 20 / 10 s |
| Label | 3 | 3 / 10 s |
| Return label | | 3 / 10 s |
| Documents | 5 | 1 / 2 s |
| ETGB | 5 | 5 / 10 s |
| Void | 5 | 2 / 1 s |
| Create pickup | 5 | 5 / 10 s |
| Cancel pickup | 5 | 5 / 10 s |
| List pickups | 20 | 5 / 10 s |

---

If your answer is not here, write to [destek@navlungo.com](mailto:destek@navlungo.com). Include the environment (QA or production), the date and time of the request, the `reference` or `searchId`, and the error response you received. Do not send your `client_secret` or token.

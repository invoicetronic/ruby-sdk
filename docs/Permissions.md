# Invoicetronic_Sdk::Permissions

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **company** | **String** | Companies: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also creates, updates and deletes them. | [optional] |
| **_send** | **String** | Outgoing invoices: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also sends and validates invoices. | [optional] |
| **receive** | **String** | Incoming invoices: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also deletes them. | [optional] |
| **webhook** | **String** | Webhooks: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also creates, updates and deletes them. | [optional] |
| **update** | **String** | SDI status updates of outgoing invoices. | [optional] |
| **log** | **String** | Event log. | [optional] |
| **webhookhistory** | **String** | Webhook delivery history. | [optional] |
| **export** | **String** | Invoice export. | [optional] |
| **status** | **String** | Account status (remaining operations and signatures). | [optional] |

## Example

```ruby
require 'invoicetronic_sdk'

instance = Invoicetronic_Sdk::Permissions.new(
  company: null,
  _send: null,
  receive: null,
  webhook: null,
  update: null,
  log: null,
  webhookhistory: null,
  export: null,
  status: null
)
```


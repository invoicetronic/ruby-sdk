# Invoicetronic_Sdk::SubkeyApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**subkey_get**](SubkeyApi.md#subkey_get) | **GET** /subkey | List restricted keys |
| [**subkey_id_delete**](SubkeyApi.md#subkey_id_delete) | **DELETE** /subkey/{id} | Delete a restricted key |
| [**subkey_id_get**](SubkeyApi.md#subkey_id_get) | **GET** /subkey/{id} | Get a restricted key by id |
| [**subkey_id_roll_post**](SubkeyApi.md#subkey_id_roll_post) | **POST** /subkey/{id}/roll | Roll the secrets of a restricted key |
| [**subkey_post**](SubkeyApi.md#subkey_post) | **POST** /subkey | Add a restricted key |
| [**subkey_put**](SubkeyApi.md#subkey_put) | **PUT** /subkey | Update a restricted key |


## subkey_get

> <Array<SubKey>> subkey_get(opts)

List restricted keys

Retrieve a paginated list of the restricted keys of the calling main key. Secrets are never included.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company's invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets `403 Forbidden` with `code` = `subkey_not_allowed`.  **Onboarding a company in two calls.** Create the company with `POST /company`, then create a restricted key limited to it with `POST /subkey` and `company_ids` = `[<company id>]`. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** `test_key` and `live_key` are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with `POST /subkey/{id}/roll`: its id, permissions, companies and CORS origins stay the same. Pass `expires_in_hours` (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. `company`, `send`, `receive` and `webhook` accept `Read` or `Write`; `update`, `log`, `webhookhistory`, `export` and `status` accept only `Read`. A missing resource means no access. Each permission cannot exceed the one of your main key (`400`, `code` = `permission_exceeds_parent`). On creation, omitted or empty `permissions` copy those of your main key at that moment.  | Resource | `Read` | `Write` | |---|---|---| | `company` | list and read companies | also create, update and delete them | | `send` | list and read outgoing invoices | also send and validate invoices | | `receive` | list and read incoming invoices | also delete them | | `webhook` | list and read webhooks | also create, update and delete them | | `update`, `log`, `webhookhistory`, `export`, `status` | read | — |  **Companies.** Omitted or empty `company_ids` give access to all the companies of your account, including the ones created later. Every id must belong to your account (`400`, `code` = `company_not_found`). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (`400`, `code` = `subkey_limit_reached`). Operations performed with restricted keys use the credits of your account. 

### Examples

```ruby
require 'time'
require 'invoicetronic_sdk'
# setup authorization
Invoicetronic_Sdk.configure do |config|
  # Configure HTTP basic authorization: Basic
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'
end

api_instance = Invoicetronic_Sdk::SubkeyApi.new
opts = {
  page: 56, # Integer | Page number.
  page_size: 56, # Integer | Items per page. Cannot be greater than 200.
  company_id: 56, # Integer | Company id
  active: true, # Boolean | Active keys only (true) or inactive only (false).
  q: 'q_example' # String | Human-readable label: free-text search.
}

begin
  # List restricted keys
  result = api_instance.subkey_get(opts)
  p result
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_get: #{e}"
end
```

#### Using the subkey_get_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<SubKey>>, Integer, Hash)> subkey_get_with_http_info(opts)

```ruby
begin
  # List restricted keys
  data, status_code, headers = api_instance.subkey_get_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<SubKey>>
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_get_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** | Page number. | [optional][default to 1] |
| **page_size** | **Integer** | Items per page. Cannot be greater than 200. | [optional][default to 100] |
| **company_id** | **Integer** | Company id | [optional] |
| **active** | **Boolean** | Active keys only (true) or inactive only (false). | [optional] |
| **q** | **String** | Human-readable label: free-text search. | [optional] |

### Return type

[**Array&lt;SubKey&gt;**](SubKey.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json


## subkey_id_delete

> <SubKey> subkey_id_delete(id)

Delete a restricted key

Delete a restricted key of the calling main key. It stops authenticating at once.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company's invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets `403 Forbidden` with `code` = `subkey_not_allowed`.  **Onboarding a company in two calls.** Create the company with `POST /company`, then create a restricted key limited to it with `POST /subkey` and `company_ids` = `[<company id>]`. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** `test_key` and `live_key` are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with `POST /subkey/{id}/roll`: its id, permissions, companies and CORS origins stay the same. Pass `expires_in_hours` (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. `company`, `send`, `receive` and `webhook` accept `Read` or `Write`; `update`, `log`, `webhookhistory`, `export` and `status` accept only `Read`. A missing resource means no access. Each permission cannot exceed the one of your main key (`400`, `code` = `permission_exceeds_parent`). On creation, omitted or empty `permissions` copy those of your main key at that moment.  | Resource | `Read` | `Write` | |---|---|---| | `company` | list and read companies | also create, update and delete them | | `send` | list and read outgoing invoices | also send and validate invoices | | `receive` | list and read incoming invoices | also delete them | | `webhook` | list and read webhooks | also create, update and delete them | | `update`, `log`, `webhookhistory`, `export`, `status` | read | — |  **Companies.** Omitted or empty `company_ids` give access to all the companies of your account, including the ones created later. Every id must belong to your account (`400`, `code` = `company_not_found`). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (`400`, `code` = `subkey_limit_reached`). Operations performed with restricted keys use the credits of your account. 

### Examples

```ruby
require 'time'
require 'invoicetronic_sdk'
# setup authorization
Invoicetronic_Sdk.configure do |config|
  # Configure HTTP basic authorization: Basic
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'
end

api_instance = Invoicetronic_Sdk::SubkeyApi.new
id = 56 # Integer | Item id

begin
  # Delete a restricted key
  result = api_instance.subkey_id_delete(id)
  p result
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_id_delete: #{e}"
end
```

#### Using the subkey_id_delete_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubKey>, Integer, Hash)> subkey_id_delete_with_http_info(id)

```ruby
begin
  # Delete a restricted key
  data, status_code, headers = api_instance.subkey_id_delete_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubKey>
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_id_delete_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** | Item id |  |

### Return type

[**SubKey**](SubKey.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json


## subkey_id_get

> <SubKey> subkey_id_get(id)

Get a restricted key by id

Retrieve a restricted key of the calling main key. Secrets are never included.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company's invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets `403 Forbidden` with `code` = `subkey_not_allowed`.  **Onboarding a company in two calls.** Create the company with `POST /company`, then create a restricted key limited to it with `POST /subkey` and `company_ids` = `[<company id>]`. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** `test_key` and `live_key` are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with `POST /subkey/{id}/roll`: its id, permissions, companies and CORS origins stay the same. Pass `expires_in_hours` (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. `company`, `send`, `receive` and `webhook` accept `Read` or `Write`; `update`, `log`, `webhookhistory`, `export` and `status` accept only `Read`. A missing resource means no access. Each permission cannot exceed the one of your main key (`400`, `code` = `permission_exceeds_parent`). On creation, omitted or empty `permissions` copy those of your main key at that moment.  | Resource | `Read` | `Write` | |---|---|---| | `company` | list and read companies | also create, update and delete them | | `send` | list and read outgoing invoices | also send and validate invoices | | `receive` | list and read incoming invoices | also delete them | | `webhook` | list and read webhooks | also create, update and delete them | | `update`, `log`, `webhookhistory`, `export`, `status` | read | — |  **Companies.** Omitted or empty `company_ids` give access to all the companies of your account, including the ones created later. Every id must belong to your account (`400`, `code` = `company_not_found`). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (`400`, `code` = `subkey_limit_reached`). Operations performed with restricted keys use the credits of your account. 

### Examples

```ruby
require 'time'
require 'invoicetronic_sdk'
# setup authorization
Invoicetronic_Sdk.configure do |config|
  # Configure HTTP basic authorization: Basic
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'
end

api_instance = Invoicetronic_Sdk::SubkeyApi.new
id = 56 # Integer | Item id

begin
  # Get a restricted key by id
  result = api_instance.subkey_id_get(id)
  p result
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_id_get: #{e}"
end
```

#### Using the subkey_id_get_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubKey>, Integer, Hash)> subkey_id_get_with_http_info(id)

```ruby
begin
  # Get a restricted key by id
  data, status_code, headers = api_instance.subkey_id_get_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubKey>
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_id_get_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** | Item id |  |

### Return type

[**SubKey**](SubKey.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json


## subkey_id_roll_post

> <SubKeyWithSecrets> subkey_id_roll_post(id, opts)

Roll the secrets of a restricted key

Generate new `test_key` and `live_key` for a restricted key, keeping its id, permissions, companies and CORS origins. The replaced secrets stop working at once, or after `expires_in_hours` to migrate without downtime. The response carries the new secrets: store them safely.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company's invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets `403 Forbidden` with `code` = `subkey_not_allowed`.  **Onboarding a company in two calls.** Create the company with `POST /company`, then create a restricted key limited to it with `POST /subkey` and `company_ids` = `[<company id>]`. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** `test_key` and `live_key` are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with `POST /subkey/{id}/roll`: its id, permissions, companies and CORS origins stay the same. Pass `expires_in_hours` (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. `company`, `send`, `receive` and `webhook` accept `Read` or `Write`; `update`, `log`, `webhookhistory`, `export` and `status` accept only `Read`. A missing resource means no access. Each permission cannot exceed the one of your main key (`400`, `code` = `permission_exceeds_parent`). On creation, omitted or empty `permissions` copy those of your main key at that moment.  | Resource | `Read` | `Write` | |---|---|---| | `company` | list and read companies | also create, update and delete them | | `send` | list and read outgoing invoices | also send and validate invoices | | `receive` | list and read incoming invoices | also delete them | | `webhook` | list and read webhooks | also create, update and delete them | | `update`, `log`, `webhookhistory`, `export`, `status` | read | — |  **Companies.** Omitted or empty `company_ids` give access to all the companies of your account, including the ones created later. Every id must belong to your account (`400`, `code` = `company_not_found`). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (`400`, `code` = `subkey_limit_reached`). Operations performed with restricted keys use the credits of your account. 

### Examples

```ruby
require 'time'
require 'invoicetronic_sdk'
# setup authorization
Invoicetronic_Sdk.configure do |config|
  # Configure HTTP basic authorization: Basic
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'
end

api_instance = Invoicetronic_Sdk::SubkeyApi.new
id = 56 # Integer | Item id
opts = {
  expires_in_hours: 56 # Integer | Hours the replaced secrets keep working, from 1 to 168. When omitted, they stop working at once.
}

begin
  # Roll the secrets of a restricted key
  result = api_instance.subkey_id_roll_post(id, opts)
  p result
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_id_roll_post: #{e}"
end
```

#### Using the subkey_id_roll_post_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubKeyWithSecrets>, Integer, Hash)> subkey_id_roll_post_with_http_info(id, opts)

```ruby
begin
  # Roll the secrets of a restricted key
  data, status_code, headers = api_instance.subkey_id_roll_post_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubKeyWithSecrets>
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_id_roll_post_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** | Item id |  |
| **expires_in_hours** | **Integer** | Hours the replaced secrets keep working, from 1 to 168. When omitted, they stop working at once. | [optional] |

### Return type

[**SubKeyWithSecrets**](SubKeyWithSecrets.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json


## subkey_post

> <SubKeyWithSecrets> subkey_post(sub_key_request)

Add a restricted key

Create a restricted key under the calling main key. The response is the only one carrying `test_key` and `live_key`, together with the one of a roll: store them safely.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company's invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets `403 Forbidden` with `code` = `subkey_not_allowed`.  **Onboarding a company in two calls.** Create the company with `POST /company`, then create a restricted key limited to it with `POST /subkey` and `company_ids` = `[<company id>]`. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** `test_key` and `live_key` are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with `POST /subkey/{id}/roll`: its id, permissions, companies and CORS origins stay the same. Pass `expires_in_hours` (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. `company`, `send`, `receive` and `webhook` accept `Read` or `Write`; `update`, `log`, `webhookhistory`, `export` and `status` accept only `Read`. A missing resource means no access. Each permission cannot exceed the one of your main key (`400`, `code` = `permission_exceeds_parent`). On creation, omitted or empty `permissions` copy those of your main key at that moment.  | Resource | `Read` | `Write` | |---|---|---| | `company` | list and read companies | also create, update and delete them | | `send` | list and read outgoing invoices | also send and validate invoices | | `receive` | list and read incoming invoices | also delete them | | `webhook` | list and read webhooks | also create, update and delete them | | `update`, `log`, `webhookhistory`, `export`, `status` | read | — |  **Companies.** Omitted or empty `company_ids` give access to all the companies of your account, including the ones created later. Every id must belong to your account (`400`, `code` = `company_not_found`). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (`400`, `code` = `subkey_limit_reached`). Operations performed with restricted keys use the credits of your account. 

### Examples

```ruby
require 'time'
require 'invoicetronic_sdk'
# setup authorization
Invoicetronic_Sdk.configure do |config|
  # Configure HTTP basic authorization: Basic
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'
end

api_instance = Invoicetronic_Sdk::SubkeyApi.new
sub_key_request = Invoicetronic_Sdk::SubKeyRequest.new({description: 'Studio Rossi Srl'}) # SubKeyRequest | 

begin
  # Add a restricted key
  result = api_instance.subkey_post(sub_key_request)
  p result
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_post: #{e}"
end
```

#### Using the subkey_post_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubKeyWithSecrets>, Integer, Hash)> subkey_post_with_http_info(sub_key_request)

```ruby
begin
  # Add a restricted key
  data, status_code, headers = api_instance.subkey_post_with_http_info(sub_key_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubKeyWithSecrets>
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_post_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **sub_key_request** | [**SubKeyRequest**](SubKeyRequest.md) |  |  |

### Return type

[**SubKeyWithSecrets**](SubKeyWithSecrets.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json


## subkey_put

> <SubKey> subkey_put(sub_key_update)

Update a restricted key

Replace the description, active flag, permissions, companies and CORS origins of a restricted key. Omitted `permissions`, `company_ids` or `cors_origins` mean none. A stale `version` fails with `422`.  **Restricted keys** are API keys created under your main key, with the permissions and companies you choose. Use them to give each of your customers, integrations or collaborators only the access they need: a restricted key limited to one company sees only that company's invoices, updates, webhooks and events.  The [Restricted Keys documentation page](https://invoicetronic.com/en/docs/sub-keys/) covers the whole feature, including managing restricted keys from the Dashboard.  Only a main key can manage restricted keys: a restricted key calling these endpoints gets `403 Forbidden` with `code` = `subkey_not_allowed`.  **Onboarding a company in two calls.** Create the company with `POST /company`, then create a restricted key limited to it with `POST /subkey` and `company_ids` = `[<company id>]`. Hand the key to your customer: it can operate only on that company.  **Secrets are shown once.** `test_key` and `live_key` are returned only when a key is created or rolled, never by reads. Store them safely. If a secret is lost or exposed, roll the key with `POST /subkey/{id}/roll`: its id, permissions, companies and CORS origins stay the same. Pass `expires_in_hours` (up to 168) to keep the replaced secrets working while you migrate; without it they stop working at once.  **Permissions** are set per resource. `company`, `send`, `receive` and `webhook` accept `Read` or `Write`; `update`, `log`, `webhookhistory`, `export` and `status` accept only `Read`. A missing resource means no access. Each permission cannot exceed the one of your main key (`400`, `code` = `permission_exceeds_parent`). On creation, omitted or empty `permissions` copy those of your main key at that moment.  | Resource | `Read` | `Write` | |---|---|---| | `company` | list and read companies | also create, update and delete them | | `send` | list and read outgoing invoices | also send and validate invoices | | `receive` | list and read incoming invoices | also delete them | | `webhook` | list and read webhooks | also create, update and delete them | | `update`, `log`, `webhookhistory`, `export`, `status` | read | — |  **Companies.** Omitted or empty `company_ids` give access to all the companies of your account, including the ones created later. Every id must belong to your account (`400`, `code` = `company_not_found`). A restricted key limited to some companies cannot see the companies it creates: use your main key for onboarding.  **Limits.** An account can hold up to 1,000 restricted keys (`400`, `code` = `subkey_limit_reached`). Operations performed with restricted keys use the credits of your account. 

### Examples

```ruby
require 'time'
require 'invoicetronic_sdk'
# setup authorization
Invoicetronic_Sdk.configure do |config|
  # Configure HTTP basic authorization: Basic
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'
end

api_instance = Invoicetronic_Sdk::SubkeyApi.new
sub_key_update = Invoicetronic_Sdk::SubKeyUpdate.new({description: 'Studio Rossi Srl'}) # SubKeyUpdate | 

begin
  # Update a restricted key
  result = api_instance.subkey_put(sub_key_update)
  p result
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_put: #{e}"
end
```

#### Using the subkey_put_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubKey>, Integer, Hash)> subkey_put_with_http_info(sub_key_update)

```ruby
begin
  # Update a restricted key
  data, status_code, headers = api_instance.subkey_put_with_http_info(sub_key_update)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubKey>
rescue Invoicetronic_Sdk::ApiError => e
  puts "Error when calling SubkeyApi->subkey_put_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **sub_key_update** | [**SubKeyUpdate**](SubKeyUpdate.md) |  |  |

### Return type

[**SubKey**](SubKey.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json


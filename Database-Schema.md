## `users`
| column_name     | data_type | details                 |
|-----------------|-----------|-------------------------|
| id              | integer   | primary key, not null   |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |
| email           | text      | not null, index, unique |
| password_digest | text      | not null                |
| session_token   | text      | not null, index, unique |
| first_name      | text      |                         |
| last_name       | text      |                         |

* index on email, unique: true
* index on session_token, unique: true

## `organizations`
| column_nam | data_type | details               |
|------------|-----------|-----------------------|
| id         | integer   | primary key, not null |
| created_at | datetime  | not null              |
| updated_at | datetime  | not null              |
| name       | text      |                       |
| owner_id   | integer   | not null, unique index|

* `owner_id` references `users` table primary key (`id`)

## `members`
| column_name | data_type | details      |
|-------------|-----------|--------------|
| user_id     | integer   | not null     |
| biz_id      | integer   | not null     |
| rbac        | jsonb     | default '{}' |

* index on `[user_id, biz_id]`, unique: true
* rbac is a json object that will handle access control

## `invoices`
| column_name     | data_type | details                 |
|-----------------|-----------|-------------------------|
| id              | integer   | primary key, not null   |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |
| uuid            | text      | not null, index, unique |
| created_by      | integer   | not null, index         |
| invoice_type    | text      | not null                |
| invoice_type_id | integer   | not null, index         |
| due_date        | datetime  |                         |
| invoice_number  | integer   |                         |
| total_due       | float     |                         |
| private         | bool      | default 'false'         |
| recipient       | jsonb     | default '{}'            |

* index on uuid, unique: true
    * used for fetching and url slug
* index on created_by
* `recipient` is a jsonb data type to allow user to have custom formatting. ie. A user can can include a name, address, and/or phone number etc. Jsonb also has the additional benefit of being searchable within the block - can search for a name, email, or even address.

#### `polymorphic association`
Both a user and a business can be associated to an invoice. A user can create an invoice on behalf of the business they are associated with. If a user is not associated with a business then the invoice will be associated to the user.

invoice_type: `individual` or `biz`
<br>
invoice_type_id: an id referencing respective table's primary key

## `invoice_items`
| column_name     | data_type | details                 |
|-----------------|-----------|-------------------------|
| id              | integer   | primary key, not null   |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |
| description     | text      | not null                |
| quantity        | integer   |                         |
| per_item        | float     |                         |
| invoice_id      | integer   | not null, index         |

* `invoice_id` references `invoices` table primary key (`id`)

Note: may consider a `invoice_invoice_items` join table later to allow users to quickly add items they already used before. Not necessary in this MVP at this time.
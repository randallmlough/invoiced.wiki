## `Users`
| column_name     | data_type | details                 |
|-----------------|-----------|-------------------------|
| id              | integer   | primary key, not null   |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |
| email           | text      | not null, index, unique |
| password_digest | text      | not null                |
| session_token   | text      | not null, index, unique |
| name            | text      |                         |


- index on email, unique: true
- index on session_token, unique: true

## `Businesses`
| column_nam | data_type | details               |
|------------|-----------|-----------------------|
| id         | integer   | primary key, not null |
| created_at | datetime  | not null              |
| updated_at | datetime  | not null              |
| name       | text      |                       |


## `Members`
| column_name | data_type | details  |
|-------------|-----------|----------|
| user_id     | integer   | not null |
| biz_id      | integer   | not null |

- index on `[user_id, biz_id]`, unique: true


## `Invoices`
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
| items           | jsonb     | default '[]'            |


- index on uuid, unique: true
    - used for fetching
- index on created_by

#### `polymorphic association`
Both a user and a business can be associated to an invoice. A user can create an invoice on behalf of the business they are associated with. If a user is not associated with a business then the invoice will be associated to the user.

invoice_type: `individual` or `biz`
<br>
invoice_type_id: unique id referencing type
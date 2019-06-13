all keys must be named in snake case (ex> key_name)

all data should have `created_at`

Products
--------

*can be modified*

|key|type of value|
|:----------:|:---------------:|
|created_at|timestamp|
|title|string|
|thumbnail|string|
|thumbnail_description|string|
|main_images|array of string|
|main_description|string|
|detail_images|array of string|
|price|number|

User
----

*can be modified*

|key|type of value|
|:----------:|:---------------:|
|created_at|timestamp|
|id|string|
|Nickname|string|
|Address|string|
|PhoneNumber|string|

Transactions
------------

*can be modified*

|key|type of value|
|:----------:|:---------------:|
|created_at|timestamp|
|product_id|string|
|user_id|string|
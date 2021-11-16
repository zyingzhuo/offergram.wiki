| Users  |  | |
| ------------- | ------------- |------------- |
| id | int  |pk, not null|
| username  | varchar  |not null, unique|
|email|varchar|not null, unique|
|hashedPassword|varchar|not null, unique|
|profilePic|varchar|unique|
|contactNumber|integer||
|paymentsVerified|boolean||
|bought|integer|not null|
|sold|integer|not null|
|followers|integer|not null|
|createdAt|timestamp||
|updatedAt|timestamp||



| products  |  | |
| ------------- | ------------- |------------- |
|id|int|pk, not null|
|name|int|FK, not null|
|image|varchar|not null|
|location|varchar|not null|
|description|varchar|unique,not null|
|price|decimal|not null|
|category|decimal|not null|
|sellerId|decimal|not null|
|createdAt|timestamp|
|updatedAt|timestamp|

* sellerId references users





| reviews  |  | |
| ------------- | ------------- |------------- |
|id|int|pk, not null|
|rating|int|not null|
|comment|varchar|not null|
|reivewerId|varchar|not null, fk|
|revieweeId|varchar|not null, fk|
|createdAt|timestamp|
|updatedAt|timestamp|

* reviewerId references users
* revieweeId references users



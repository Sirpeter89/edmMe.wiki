Users

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|userName| varchar|not null, unique|
|firstName|varchar|not null|
|lasttName|varchar|not null|
|email|varchar|not null, unique|
|hashedPassword|varchar|not null, binary string|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

Events

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|name| varchar|not null|
|eventImg| varchar|not null|
|date| datetime|not null|
|description|text|not null|
|userId|integer|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* userId references Users table

Tickets

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|price| double|not null|
|type| varchar|not null|
|ticketImg| varchar|not null|
|sold| boolean|not null|
|eventId| integer|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* eventId references Events table

PurchasedTickets

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|ticketId| integer|not null|
|userId|integer|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* ticketId references Tickets table

* userId references Users table

BookmarkedEvents

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|eventId| integer|not null|
|userId| integer|not null|

* eventId references Events table

* userId references Users table

![](https://github.com/Sirpeter89/edmMe/blob/master/dbImage.PNG)




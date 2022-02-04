Welcome to the rest-api-challenge wiki!

So, for test this app we need to create the 'store_database' and 'products' table.

## # CREATE TEABLE SCRIPT:

CREATE DATABASE `store_database` /*!40100 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci */ /*!80016 DEFAULT ENCRYPTION='N' */;


Once we have our db, we're going to paste the script to create the table and the columns.

## # CREATE TABLE AND COLUMNS SCRIPT:

_CREATE TABLE `products` (_
  _`product_id` int NOT NULL AUTO_INCREMENT,_
  _`product_item` varchar(255) NOT NULL,_
  _`price` int DEFAULT NULL,_
  _`description` text,_
  _`created_at` date DEFAULT NULL,_
  _`is_in_stock` tinyint DEFAULT NULL,_
  _PRIMARY KEY (`product_id`)_
_) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;_


Now, we just start the app under `port 8043`



## JSON REQUEST TO TEST 'INSERT PRODUCT ENDPOINT'

`{
    "product_item": "veggie sandwich",
    "product_price": "200",
    "product_description":"veggie sandwich for all veggie friends",
    "created_at":"2022-02-03",
    "is_in_stock": "false"
}`



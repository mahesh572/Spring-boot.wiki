CREATE TABLE `user` (
  `address_id` int DEFAULT NULL,
  `dob` date DEFAULT NULL,
  `id` int NOT NULL,
  `telephone` varchar(255) DEFAULT NULL,
  `created_at` datetime(6) DEFAULT NULL,
  `modified_at` datetime(6) DEFAULT NULL,
  `email_address` varchar(255) DEFAULT NULL,
  `firstname` varchar(255) DEFAULT NULL,
  `lastname` varchar(255) DEFAULT NULL,
  `password` varchar(255) DEFAULT NULL,
  `username` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`),
   
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
SELECT * FROM spring.product;





CREATE TABLE `spring`.`product` (
  `id` INT NOT NULL,
  `name` VARCHAR(255) NULL,
  `desc` TEXT NULL,
  `sku` VARCHAR(45) NULL,
  `category_id` INT NULL,
  `inventory_id` INT NULL,
  `price` DECIMAL NULL,
  `discount_id` INT NULL,
  `created_at` TIMESTAMP NULL,
  `modified_at` TIMESTAMP NULL,
  `deleted_at` TIMESTAMP NULL,
  PRIMARY KEY (`id`));

CREATE TABLE `spring`.`product_category` (
  `id` INT NOT NULL,
  `name` VARCHAR(255) NULL,
  `desc` TEXT NULL,
  `created_at` TIMESTAMP NULL,
  `modified_at` TIMESTAMP NULL,
  `deleted_at` TIMESTAMP NULL,
  PRIMARY KEY (`id`));


CREATE TABLE `spring`.`product_inventory` (
  `id` INT NOT NULL,
  `quantity` INT NULL,
  `created_at` TIMESTAMP NULL,
  `modified_at` TIMESTAMP NULL,
  `deleted_at` TIMESTAMP NULL,
  PRIMARY KEY (`id`));



CREATE TABLE `spring`.`discount` (
  `id` INT NOT NULL,
  `name` VARCHAR(45) NULL,
  `desc` TEXT NULL,
  `discount_percent` DECIMAL NULL,
  `active` TINYINT NULL,
  `created_at` TIMESTAMP NULL,
  `modified_at` TIMESTAMP NULL,
  `deleted_at` TIMESTAMP NULL,
  PRIMARY KEY (`id`));



CREATE TABLE `spring`.`order_details` (
  `id` INT NOT NULL,
  `user_id` INT NULL,
  `total` INT NULL,
  `payment_id` INT NULL,
  `created_at` TIMESTAMP NULL,
  `modified_at` TIMESTAMP NULL,
  `status` VARCHAR(45) NULL,
  PRIMARY KEY (`id`));



CREATE TABLE `spring`.`order_items` (
  `id` INT NOT NULL,
  `order_id` INT NULL,
  `product_id` INT NULL,
  `quantity` INT NULL,
  `created_at` TIMESTAMP NULL,
  `modified_at` TIMESTAMP NULL,
  PRIMARY KEY (`id`));


CREATE TABLE `spring`.`payment_details` (
  `id` INT NOT NULL,
  `order_id` INT NULL,
  `amount` INT NULL,
  `provider` VARCHAR(45) NULL,
  `status` VARCHAR(45) NULL,
  `created_at` TIMESTAMP NULL,
  `modified_at` TIMESTAMP NULL,
  PRIMARY KEY (`id`));


CREATE TABLE `spring`.`cart_item` (
  `id` INT NOT NULL,
  `session_id` INT NULL,
  `product_id` INT NULL,
  `quantity` INT NULL,
  `created_at` TIMESTAMP NULL,
  `modified_at` TIMESTAMP NULL,
  PRIMARY KEY (`id`));


CREATE TABLE `spring`.`shopping_session` (
  `id` INT NOT NULL,
  `user_id` INT NULL,
  `total` INT NULL,
  `created_at` TIMESTAMP NULL,
  `modified_at` TIMESTAMP NULL,
  PRIMARY KEY (`id`));


CREATE TABLE `spring`.`user_payment` (
  `id` INT NOT NULL,
  `user_id` INT NULL,
  `payment_type` VARCHAR(45) NULL,
  `provider` VARCHAR(45) NULL,
  `account_no` INT NULL,
  `expiry` DATE NULL,
  PRIMARY KEY (`id`));


CREATE TABLE `categories` (
  `id` int NOT NULL AUTO_INCREMENT,
  `category_name` varchar(255) DEFAULT NULL,
  `created_at` datetime(6) DEFAULT NULL,
  `deleted_at` datetime(6) DEFAULT NULL,
  `description` varchar(255) DEFAULT NULL,
  `modified_at` datetime(6) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;


'1', 'Electronics', '2025-01-23 17:06:59.186840', NULL, 'related to Electronics', NULL
'2', 'Clothing', '2025-01-23 17:07:32.933201', NULL, 'related to Clothing', NULL
'3', 'Home Goods', '2025-01-23 17:07:58.811002', NULL, 'related to Home Goods', NULL
'5', 'Personal Care', '2025-01-23 17:09:01.233651', NULL, 'related to Personal Care', NULL

CREATE TABLE `sub_categories` (
  `id` int NOT NULL AUTO_INCREMENT,
  `category_id` int DEFAULT NULL,
  `created_at` datetime(6) DEFAULT NULL,
  `deleted_at` datetime(6) DEFAULT NULL,
  `description` varchar(255) DEFAULT NULL,
  `modified_at` datetime(6) DEFAULT NULL,
  `parent_category_id` int DEFAULT NULL,
  `sub_category_name` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=22 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;



'1', '2', '2025-01-23 18:04:59.887577', NULL, 'Women\'s Clothing', NULL, '0', 'Women\'s Clothing'
'2', '2', '2025-01-23 18:06:13.694688', NULL, 'Men\'s Clothing', NULL, '0', 'Men\'s Clothing'
'3', '2', '2025-01-23 18:06:43.076249', NULL, 'Kids\' Clothing', NULL, '0', 'Kids\' Clothing'
'4', '2', '2025-01-23 18:09:31.798541', NULL, 'mens Shirts', NULL, '2', 'Shirts'
'5', '2', '2025-01-23 18:10:58.574094', NULL, 'mens Pants', NULL, '2', 'Pants'
'6', '2', '2025-01-23 18:11:10.292624', NULL, 'mens Jackets', NULL, '2', 'Jackets'
'7', '2', '2025-01-23 18:11:18.853908', NULL, 'mens Shoes', NULL, '2', 'Shoes'
'8', '2', '2025-01-23 18:12:34.317223', NULL, 'womens mens Dresses', NULL, '1', 'Dresses'
'9', '2', '2025-01-23 18:13:19.965172', NULL, 'womens mens Skirts', NULL, '1', 'Skirts'
'10', '2', '2025-01-23 18:13:27.657476', NULL, 'womens mens Tops', NULL, '1', 'Tops'
'11', '2', '2025-01-23 18:13:36.245989', NULL, 'womens mens Accessories', NULL, '1', 'Accessories'
'12', '2', '2025-01-23 18:14:42.304431', NULL, 'womens mens Outfits', NULL, '3', 'Outfits'
'13', '2', '2025-01-23 18:14:59.485687', NULL, 'kids Shoes', NULL, '3', 'Shoes'
'14', '2', '2025-01-23 18:15:09.490492', NULL, 'kids Accessories', NULL, '3', 'Accessories'
'15', '1', '2025-01-23 18:16:25.045492', NULL, 'Smartphones', NULL, '0', 'Smartphones'
'16', '1', '2025-01-23 18:16:39.189374', NULL, 'Laptops', NULL, '0', 'Laptops'
'17', '1', '2025-01-23 18:16:48.154107', NULL, 'Tablets', NULL, '0', 'Tablets'
'18', '1', '2025-01-23 18:16:55.863913', NULL, 'Headphones', NULL, '0', 'Headphones'
'19', '1', '2025-01-23 18:17:04.674342', NULL, 'Smartwatches', NULL, '0', 'Smartwatches'
'20', '1', '2025-01-23 18:17:16.485787', NULL, 'Cameras', NULL, '0', 'Cameras'
'21', '1', '2025-01-23 18:17:32.720344', NULL, 'Gaming Consoles', NULL, '0', 'Gaming Consoles'



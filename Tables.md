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


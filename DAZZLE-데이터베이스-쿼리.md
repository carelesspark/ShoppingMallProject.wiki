

-- dazzle 데이터베이스 구조 
CREATE DATABASE IF NOT EXISTS `dazzle` /*!40100 DEFAULT CHARACTER SET utf8mb3 */ /*!80016 DEFAULT ENCRYPTION='N' */;
USE `dazzle`;

-- 테이블 dazzle.address 구조 
CREATE TABLE IF NOT EXISTS `address` (
  `addr_num` int NOT NULL AUTO_INCREMENT,
  `user_num` int NOT NULL,
  `address` varchar(256) DEFAULT NULL,
  `detail_address` varchar(256) DEFAULT NULL,
  `postal_num` varchar(20) DEFAULT NULL,
  `request` varchar(256) DEFAULT NULL,
  `base` tinyint DEFAULT NULL,
  `recipient` varchar(10) DEFAULT NULL,
  `phone_num` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`addr_num`),
  KEY `FK_users_TO_address_1` (`user_num`),
  CONSTRAINT `FK_users_TO_address_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.address:~1 rows (대략적) 
INSERT INTO `address` (`addr_num`, `user_num`, `address`, `detail_address`, `postal_num`, `request`, `base`, `recipient`, `phone_num`) VALUES
	(1, 3, '경기도 안산시 단원구 원선로 67', '(원곡동, 안산서초등학교)', '15364', '문 앞에 놔주세요!', 1, '박종혁', '01000000000');

-- 테이블 dazzle.auth_id 구조 
CREATE TABLE IF NOT EXISTS `auth_id` (
  `id_num` int NOT NULL AUTO_INCREMENT,
  `user_num` int NOT NULL,
  `id` varchar(128) DEFAULT NULL,
  `pwd` varchar(128) DEFAULT NULL,
  `user_email` varchar(50) NOT NULL,
  PRIMARY KEY (`id_num`),
  KEY `FK_users_TO_auth_id_1` (`user_num`),
  CONSTRAINT `FK_users_TO_auth_id_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.auth_id:~2 rows (대략적) 
INSERT INTO `auth_id` (`id_num`, `user_num`, `id`, `pwd`, `user_email`) VALUES
	(2, 3, 'abcd1234', '1234', 'kiae1234@naver.com'),
	(3, 4, 'aaaa1234', 'aaaa1234', '123123@naver.com');

-- 테이블 dazzle.auto_kakao 구조 
CREATE TABLE IF NOT EXISTS `auto_kakao` (
  `kakao_num` int NOT NULL,
  `user_num` int NOT NULL,
  `kakao_email` varchar(256) DEFAULT NULL,
  `refresh_token` varchar(256) DEFAULT NULL,
  PRIMARY KEY (`kakao_num`),
  KEY `FK_users_TO_auto_kakao_1` (`user_num`),
  CONSTRAINT `FK_users_TO_auto_kakao_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.auto_kakao:~0 rows (대략적) 

-- 테이블 dazzle.board 구조 
CREATE TABLE IF NOT EXISTS `board` (
  `pno` int NOT NULL,
  `user_num` int NOT NULL,
  `ctgr_num` int NOT NULL,
  `title` varchar(50) DEFAULT NULL,
  `cate` varchar(50) NOT NULL,
  `posttime` datetime DEFAULT CURRENT_TIMESTAMP,
  `content` text NOT NULL,
  PRIMARY KEY (`pno`),
  KEY `FK_users_TO_board_1` (`user_num`),
  KEY `FK_codi_ctgr_TO_board_1` (`ctgr_num`),
  CONSTRAINT `FK_codi_ctgr_TO_board_1` FOREIGN KEY (`ctgr_num`) REFERENCES `codi_ctgr` (`ctgr_num`),
  CONSTRAINT `FK_users_TO_board_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.board:~0 rows (대략적) 

-- 테이블 dazzle.cart 구조 
CREATE TABLE IF NOT EXISTS `cart` (
  `cart_num` int NOT NULL AUTO_INCREMENT,
  `amount` int NOT NULL,
  `user_num` int NOT NULL,
  `product_code` varchar(30) NOT NULL,
  PRIMARY KEY (`cart_num`),
  KEY `FK_users_TO_cart_1` (`user_num`),
  KEY `FK_product_code_TO_cart_1` (`product_code`),
  CONSTRAINT `FK_product_code_TO_cart_1` FOREIGN KEY (`product_code`) REFERENCES `product_code` (`product_code`),
  CONSTRAINT `FK_users_TO_cart_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.cart:~0 rows (대략적) 

-- 테이블 dazzle.category 구조 
CREATE TABLE IF NOT EXISTS `category` (
  `category_num` int NOT NULL,
  `category_name` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`category_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.category:~5 rows (대략적) 
INSERT INTO `category` (`category_num`, `category_name`) VALUES
	(1, 'top'),
	(2, 'bottom'),
	(3, 'outer'),
	(4, 'shoes'),
	(5, 'etc');

-- 테이블 dazzle.codi_ctgr 구조 
CREATE TABLE IF NOT EXISTS `codi_ctgr` (
  `ctgr_num` int NOT NULL,
  `ctgr_name` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`ctgr_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.codi_ctgr:~0 rows (대략적) 

-- 테이블 dazzle.delivery 구조 
CREATE TABLE IF NOT EXISTS `delivery` (
  `delivery_num` int NOT NULL,
  `order_num` int NOT NULL,
  `delivery_date` datetime NOT NULL,
  `delivery_company` varchar(20) NOT NULL,
  `invoice_num` int NOT NULL,
  PRIMARY KEY (`delivery_num`),
  KEY `FK_orders_TO_delivery_1` (`order_num`),
  CONSTRAINT `FK_orders_TO_delivery_1` FOREIGN KEY (`order_num`) REFERENCES `orders` (`order_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.delivery:~0 rows (대략적) 

-- 테이블 dazzle.faq 구조 
CREATE TABLE IF NOT EXISTS `faq` (
  `faq_num` int NOT NULL,
  `question` varchar(50) DEFAULT NULL,
  `answer` varchar(200) DEFAULT NULL,
  `sub_ctgr_num` int NOT NULL,
  PRIMARY KEY (`faq_num`),
  KEY `FK_faq_sub_ctgr_TO_faq_1` (`sub_ctgr_num`),
  CONSTRAINT `FK_faq_sub_ctgr_TO_faq_1` FOREIGN KEY (`sub_ctgr_num`) REFERENCES `faq_sub_ctgr` (`sub_ctgr_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.faq:~0 rows (대략적) 

-- 테이블 dazzle.faq_ctgr 구조 
CREATE TABLE IF NOT EXISTS `faq_ctgr` (
  `ctgr_num` int NOT NULL,
  `ctgr_name` varchar(10) DEFAULT NULL,
  PRIMARY KEY (`ctgr_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.faq_ctgr:~0 rows (대략적) 

-- 테이블 dazzle.faq_sub_ctgr 구조 
CREATE TABLE IF NOT EXISTS `faq_sub_ctgr` (
  `sub_ctgr_num` int NOT NULL,
  `sub_ctgr_name` varchar(10) DEFAULT NULL,
  `ctgr_num` int NOT NULL,
  PRIMARY KEY (`sub_ctgr_num`),
  KEY `FK_faq_ctgr_TO_faq_sub_ctgr_1` (`ctgr_num`),
  CONSTRAINT `FK_faq_ctgr_TO_faq_sub_ctgr_1` FOREIGN KEY (`ctgr_num`) REFERENCES `faq_ctgr` (`ctgr_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.faq_sub_ctgr:~0 rows (대략적) 

-- 테이블 dazzle.file 구조 
CREATE TABLE IF NOT EXISTS `file` (
  `fno` int NOT NULL,
  `pno` int NOT NULL,
  `fname` int DEFAULT NULL,
  PRIMARY KEY (`fno`),
  KEY `FK_board_TO_file_1` (`pno`),
  CONSTRAINT `FK_board_TO_file_1` FOREIGN KEY (`pno`) REFERENCES `board` (`pno`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.file:~0 rows (대략적) 

-- 테이블 dazzle.inquiry 구조 
CREATE TABLE IF NOT EXISTS `inquiry` (
  `inquiry_num` int NOT NULL AUTO_INCREMENT,
  `user_num` int NOT NULL,
  `product_num` int NOT NULL,
  `inquiry_date` timestamp NULL DEFAULT NULL,
  `inquiry_title` text,
  `inquiry_content` text,
  PRIMARY KEY (`inquiry_num`),
  KEY `FK_product_num_TO_inquiry_1` (`product_num`),
  KEY `FK_users_TO_inquiry_1` (`user_num`),
  CONSTRAINT `FK_product_num_TO_inquiry_1` FOREIGN KEY (`product_num`) REFERENCES `product` (`product_num`),
  CONSTRAINT `FK_users_TO_inquiry_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.inquiry:~1 rows (대략적) 
INSERT INTO `inquiry` (`inquiry_num`, `user_num`, `product_num`, `inquiry_date`, `inquiry_title`, `inquiry_content`) VALUES
	(1, 3, 5, '2024-04-11 18:45:54', '혹시 배송 빠른가요?', '배송이 빠른가요?');

-- 테이블 dazzle.inquiry_answer 구조 
CREATE TABLE IF NOT EXISTS `inquiry_answer` (
  `answer_num` int NOT NULL,
  `answer` varchar(100) DEFAULT NULL,
  `answer_date` datetime DEFAULT NULL,
  `inquiry_num` int NOT NULL,
  PRIMARY KEY (`answer_num`),
  KEY `FK_inquiry_TO_inquiry_answer_1` (`inquiry_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.inquiry_answer:~0 rows (대략적) 

-- 테이블 dazzle.orders 구조 
CREATE TABLE IF NOT EXISTS `orders` (
  `order_num` int NOT NULL AUTO_INCREMENT,
  `user_num` int NOT NULL,
  `order_date` datetime NOT NULL,
  `address` varchar(256) NOT NULL,
  `detail_address` varchar(256) NOT NULL,
  `postal_num` varchar(20) NOT NULL,
  `delivery_price` int NOT NULL,
  `recipient` varchar(10) DEFAULT NULL,
  `request` varchar(256) DEFAULT NULL,
  `payment` varchar(20) NOT NULL,
  `phone_num` varchar(20) DEFAULT NULL,
  `order_type` tinyint DEFAULT NULL,
  `points` int DEFAULT NULL,
  `totalPrice` int DEFAULT NULL,
  PRIMARY KEY (`order_num`),
  KEY `FK_users_TO_orders_1` (`user_num`),
  CONSTRAINT `FK_users_TO_orders_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB AUTO_INCREMENT=8 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.orders:~6 rows (대략적) 
INSERT INTO `orders` (`order_num`, `user_num`, `order_date`, `address`, `detail_address`, `postal_num`, `delivery_price`, `recipient`, `request`, `payment`, `phone_num`, `order_type`, `points`, `totalPrice`) VALUES
	(2, 3, '2024-04-12 03:24:45', '경기도 안산시 단원구 원선로 67', ' (원곡동, 안산서초등학교)', '15364', 0, '박종혁', '문 앞에 놔주세요!', '카카오페이', '01000000000', NULL, 0, 60000),
	(3, 3, '2024-04-12 03:25:41', '경기도 안산시 단원구 원선로 67', ' (원곡동, 안산서초등학교)', '15364', 0, '박종혁', '문 앞에 놔주세요!', '카카오페이', '01000000000', NULL, 0, 60000),
	(4, 3, '2024-04-12 03:25:48', '경기도 안산시 단원구 원선로 67', ' (원곡동, 안산서초등학교)', '15364', 0, '박종혁', '문 앞에 놔주세요!', '계좌이체', '01000000000', NULL, 0, 60000),
	(5, 3, '2024-04-12 03:28:50', '경기도 안산시 단원구 원선로 67', ' (원곡동, 안산서초등학교)', '15364', 0, '박종혁', '문 앞에 놔주세요!', '카카오페이', '01000000000', NULL, 0, 60000),
	(6, 3, '2024-04-12 03:30:27', '경기도 안산시 단원구 원선로 67', ' (원곡동, 안산서초등학교)', '15364', 0, '박종혁', '문 앞에 놔주세요!', '계좌이체', '01000000000', NULL, 0, 60000),
	(7, 3, '2024-04-12 03:34:04', '경기도 안산시 단원구 원선로 67', ' (원곡동, 안산서초등학교)', '15364', 0, '박종혁', '문 앞에 놔주세요!', '계좌이체', '01000000000', NULL, 0, 60000);

-- 테이블 dazzle.order_detail 구조 
CREATE TABLE IF NOT EXISTS `order_detail` (
  `order_detail_num` int NOT NULL AUTO_INCREMENT,
  `order_num` int NOT NULL,
  `product_code` varchar(30) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci NOT NULL,
  `product_state` varchar(20) NOT NULL,
  `amount` int DEFAULT NULL,
  `total_price` int NOT NULL,
  PRIMARY KEY (`order_detail_num`),
  KEY `FK_product_code_TO_order_detail_1` (`product_code`),
  KEY `FK_orders_TO_order_detail_1` (`order_num`),
  CONSTRAINT `FK_orders_TO_order_detail_1` FOREIGN KEY (`order_num`) REFERENCES `orders` (`order_num`),
  CONSTRAINT `FK_product_code_TO_order_detail_1` FOREIGN KEY (`product_code`) REFERENCES `product_code` (`product_code`)
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.order_detail:~6 rows (대략적) 
INSERT INTO `order_detail` (`order_detail_num`, `order_num`, `product_code`, `product_state`, `amount`, `total_price`) VALUES
	(1, 2, '1', '상품 준비 중', 2, 60000),
	(2, 3, '1', '상품 준비 중', 2, 60000),
	(3, 4, '1', '상품 준비 중', 2, 60000),
	(4, 5, '1', '상품 준비 중', 2, 60000),
	(5, 6, '1', '상품 준비 중', 2, 60000),
	(6, 7, '1', '환불 거절', 2, 60000);

-- 테이블 dazzle.point 구조 
CREATE TABLE IF NOT EXISTS `point` (
  `point_num` int NOT NULL AUTO_INCREMENT,
  `user_num` int NOT NULL,
  `points` int NOT NULL,
  `point_type` tinyint DEFAULT NULL,
  PRIMARY KEY (`point_num`) USING BTREE,
  KEY `FK_users_TO_point_1` (`user_num`),
  CONSTRAINT `FK_users_TO_point_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB AUTO_INCREMENT=8 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.point:~1 rows (대략적) 
INSERT INTO `point` (`point_num`, `user_num`, `points`, `point_type`) VALUES
	(7, 3, 600, 0);

-- 테이블 dazzle.product 구조 
CREATE TABLE IF NOT EXISTS `product` (
  `product_num` int NOT NULL AUTO_INCREMENT,
  `product_name` varchar(30) DEFAULT NULL,
  `product_info` varchar(100) DEFAULT NULL,
  `product_date` date DEFAULT NULL,
  `product_sell` int DEFAULT NULL,
  `product_price` int DEFAULT NULL,
  `modify_date` datetime DEFAULT NULL,
  `delete_date` datetime DEFAULT NULL,
  `registration_status` tinyint DEFAULT NULL,
  `sub_category_num` int NOT NULL,
  PRIMARY KEY (`product_num`),
  KEY `FK_sub_category_TO_product_1` (`sub_category_num`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.product:~5 rows (대략적) 
INSERT INTO `product` (`product_num`, `product_name`, `product_info`, `product_date`, `product_sell`, `product_price`, `modify_date`, `delete_date`, `registration_status`, `sub_category_num`) VALUES
	(1, '상의', '<p>이번에 새로 나온 상의 입니다.</p>', '2024-04-12', 0, 39000, '2024-04-12 02:32:17', NULL, 1, 1),
	(2, '상의', '<p>이번에 새로 나온 상의 입니다.</p>', '2024-04-12', 0, 39000, '2024-04-12 02:32:18', NULL, 1, 1),
	(3, '상의', '<p>이번에 새로 나온 상의 입니다.</p>', '2024-04-12', 0, 39000, '2024-04-12 02:32:22', NULL, 1, 1),
	(4, '123', '<p>123</p>', '2024-04-12', NULL, 123, NULL, NULL, 1, 1),
	(5, '신상 상의', '<p>새로나온 신상 상의입니다.</p>', '2024-04-12', NULL, 30000, NULL, NULL, 1, 1);

-- 테이블 dazzle.product_code 구조 
CREATE TABLE IF NOT EXISTS `product_code` (
  `product_code` varchar(30) NOT NULL,
  `size_num` int NOT NULL,
  PRIMARY KEY (`product_code`),
  KEY `FK_product_size_TO_product_code_1` (`size_num`),
  CONSTRAINT `FK_product_size_TO_product_code_1` FOREIGN KEY (`size_num`) REFERENCES `product_size` (`size_num`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.product_code:~1 rows (대략적) 
INSERT INTO `product_code` (`product_code`, `size_num`) VALUES
	('1', 1);

-- 테이블 dazzle.product_color 구조 
CREATE TABLE IF NOT EXISTS `product_color` (
  `color_num` int NOT NULL,
  `color_name` varchar(10) DEFAULT NULL,
  `product_num` int NOT NULL,
  PRIMARY KEY (`color_num`),
  KEY `FK_product_TO_product_color_1` (`product_num`),
  CONSTRAINT `FK_product_TO_product_color_1` FOREIGN KEY (`product_num`) REFERENCES `product` (`product_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.product_color:~1 rows (대략적) 
INSERT INTO `product_color` (`color_num`, `color_name`, `product_num`) VALUES
	(1, 'Black', 5);

-- 테이블 dazzle.product_img 구조 
CREATE TABLE IF NOT EXISTS `product_img` (
  `img_num` int NOT NULL,
  `img_name` varchar(30) DEFAULT NULL,
  `img_type` tinyint DEFAULT NULL,
  `product_num` int NOT NULL,
  PRIMARY KEY (`img_num`),
  KEY `FK_product_TO_product_img_1` (`product_num`),
  CONSTRAINT `FK_product_TO_product_img_1` FOREIGN KEY (`product_num`) REFERENCES `product` (`product_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.product_img:~1 rows (대략적) 
INSERT INTO `product_img` (`img_num`, `img_name`, `img_type`, `product_num`) VALUES
	(1, 'clothes.jpg', 2, 5);

-- 테이블 dazzle.product_refund_or_change 구조 
CREATE TABLE IF NOT EXISTS `product_refund_or_change` (
  `refund_change_num` int NOT NULL AUTO_INCREMENT,
  `order_detail_num` int NOT NULL,
  `request_date` datetime NOT NULL,
  `refund_or_change_reason` varchar(10) NOT NULL,
  `reason_detail` varchar(300) NOT NULL,
  `refund_change_amount` int DEFAULT NULL,
  `bank` varchar(30) DEFAULT NULL,
  `account_num` varchar(30) DEFAULT NULL,
  `cancel` tinyint DEFAULT NULL,
  `change` tinyint DEFAULT NULL,
  `response_detail` varchar(300) DEFAULT NULL,
  `approve` tinyint DEFAULT NULL,
  PRIMARY KEY (`refund_change_num`),
  KEY `FK_order_detail_TO_product_refund_or_change_1` (`order_detail_num`),
  CONSTRAINT `FK_order_detail_TO_product_refund_or_change_1` FOREIGN KEY (`order_detail_num`) REFERENCES `order_detail` (`order_detail_num`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.product_refund_or_change:~1 rows (대략적) 
INSERT INTO `product_refund_or_change` (`refund_change_num`, `order_detail_num`, `request_date`, `refund_or_change_reason`, `reason_detail`, `refund_change_amount`, `bank`, `account_num`, `cancel`, `change`, `response_detail`, `approve`) VALUES
	(1, 6, '2024-04-12 03:43:23', '기타', '잘못 클릭해서 구매해버렸어요', 2, '국민은행', '000000-00-000000', 1, NULL, '단순 변심의 경우 취소/환불이 불가합니다.', -1);

-- 테이블 dazzle.product_refund_or_change_admin 구조 
CREATE TABLE IF NOT EXISTS `product_refund_or_change_admin` (
  `refund_admin_num` int NOT NULL AUTO_INCREMENT,
  `refund_or_change_reason` varchar(10) NOT NULL,
  `response_detail` varchar(300) NOT NULL,
  `refund_change_num` int NOT NULL,
  PRIMARY KEY (`refund_admin_num`),
  KEY `FK_product_refund_or_change_TO_product_refund_or_change_admin_1` (`refund_change_num`),
  CONSTRAINT `FK_product_refund_or_change_TO_product_refund_or_change_admin_1` FOREIGN KEY (`refund_change_num`) REFERENCES `product_refund_or_change` (`refund_change_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.product_refund_or_change_admin:~0 rows (대략적) 

-- 테이블 dazzle.product_size 구조 
CREATE TABLE IF NOT EXISTS `product_size` (
  `size_num` int NOT NULL,
  `size_name` varchar(20) DEFAULT NULL,
  `product_stock` int DEFAULT NULL,
  `color_num` int NOT NULL,
  PRIMARY KEY (`size_num`),
  KEY `FK_product_color_TO_product_size_1` (`color_num`),
  CONSTRAINT `FK_product_color_TO_product_size_1` FOREIGN KEY (`color_num`) REFERENCES `product_color` (`color_num`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.product_size:~1 rows (대략적) 
INSERT INTO `product_size` (`size_num`, `size_name`, `product_stock`, `color_num`) VALUES
	(1, 'M', 10, 1);

-- 테이블 dazzle.reply 구조 
CREATE TABLE IF NOT EXISTS `reply` (
  `rno` int NOT NULL,
  `pno` int NOT NULL,
  `user_num` int NOT NULL,
  `rcontent` varchar(256) DEFAULT NULL,
  PRIMARY KEY (`rno`),
  KEY `FK_board_TO_reply_1` (`pno`),
  KEY `FK_users_TO_reply_1` (`user_num`),
  CONSTRAINT `FK_board_TO_reply_1` FOREIGN KEY (`pno`) REFERENCES `board` (`pno`),
  CONSTRAINT `FK_users_TO_reply_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.reply:~0 rows (대략적) 

-- 테이블 dazzle.review 구조 
CREATE TABLE IF NOT EXISTS `review` (
  `review_num` int NOT NULL,
  `review_content` varchar(100) DEFAULT NULL,
  `review_ratings` int DEFAULT NULL,
  `review_date` date DEFAULT NULL,
  `user_num` int NOT NULL,
  `product_code` varchar(30) NOT NULL,
  PRIMARY KEY (`review_num`),
  KEY `FK_users_TO_review_1` (`user_num`),
  KEY `FK_product_code_TO_review_1` (`product_code`),
  CONSTRAINT `FK_product_code_TO_review_1` FOREIGN KEY (`product_code`) REFERENCES `product_code` (`product_code`),
  CONSTRAINT `FK_users_TO_review_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.review:~0 rows (대략적) 

-- 테이블 dazzle.review_img 구조 
CREATE TABLE IF NOT EXISTS `review_img` (
  `review_img_num` int NOT NULL,
  `review_img` varchar(100) DEFAULT NULL,
  `review_num` int NOT NULL,
  PRIMARY KEY (`review_img_num`),
  KEY `FK_review_TO_review_img_1` (`review_num`),
  CONSTRAINT `FK_review_TO_review_img_1` FOREIGN KEY (`review_num`) REFERENCES `review` (`review_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.review_img:~0 rows (대략적) 

-- 테이블 dazzle.sub_category 구조 
CREATE TABLE IF NOT EXISTS `sub_category` (
  `sub_category_num` int NOT NULL,
  `sub_category_name` varchar(20) DEFAULT NULL,
  `category_num` int NOT NULL,
  PRIMARY KEY (`sub_category_num`),
  KEY `FK_category_TO_sub_category_1` (`category_num`),
  CONSTRAINT `FK_category_TO_sub_category_1` FOREIGN KEY (`category_num`) REFERENCES `category` (`category_num`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.sub_category:~3 rows (대략적) 
INSERT INTO `sub_category` (`sub_category_num`, `sub_category_name`, `category_num`) VALUES
	(1, 'longSleeve', 1),
	(2, 'shortSleeve', 1),
	(3, 'hoodie', 1);

-- 테이블 dazzle.users 구조 
CREATE TABLE IF NOT EXISTS `users` (
  `user_num` int NOT NULL AUTO_INCREMENT,
  `user_name` varchar(20) DEFAULT NULL,
  `login_type` varchar(10) DEFAULT NULL,
  `is_admin` tinyint DEFAULT NULL,
  PRIMARY KEY (`user_num`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.users:~2 rows (대략적) 
INSERT INTO `users` (`user_num`, `user_name`, `login_type`, `is_admin`) VALUES
	(3, '박종혁', '유저', 0),
	(4, '11', '관리자', 1);

-- 테이블 dazzle.user_info 구조 
CREATE TABLE IF NOT EXISTS `user_info` (
  `user_info_num` int NOT NULL AUTO_INCREMENT,
  `user_num` int NOT NULL,
  `user_phone` varchar(20) DEFAULT NULL,
  `user_rank` varchar(256) DEFAULT NULL,
  `user_join_date` datetime DEFAULT NULL,
  `user_update_date` datetime DEFAULT NULL,
  `user_delete_date` datetime DEFAULT NULL,
  `is_black_list` tinyint DEFAULT NULL,
  PRIMARY KEY (`user_info_num`),
  KEY `FK_users_TO_user_info_1` (`user_num`),
  CONSTRAINT `FK_users_TO_user_info_1` FOREIGN KEY (`user_num`) REFERENCES `users` (`user_num`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 dazzle.user_info:~2 rows (대략적) 
INSERT INTO `user_info` (`user_info_num`, `user_num`, `user_phone`, `user_rank`, `user_join_date`, `user_update_date`, `user_delete_date`, `is_black_list`) VALUES
	(1, 3, NULL, 'B', '2024-04-12 02:43:58', NULL, NULL, NULL),
	(2, 4, NULL, NULL, NULL, NULL, NULL, NULL);


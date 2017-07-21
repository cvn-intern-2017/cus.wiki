# Feature 1
# 1. Specification
## 1.1 Screen name or function
- Figure 1:![](http://i.imgur.com/125ijMD.png)
- Figure 2:![](http://i.imgur.com/3vqGZV4.png)

## 1.2 Summary 
User can input link URL in text input figure 1.
Button can be submitted to appear figure 2.

## 1.3 Item descriptions
* Item 1: text input
* Item 2: placeholder text
   - Display "Nhập link cần rút gọn" string
   - When user begin to input, it hides
* Item 3: button submit to shorten URL
   - Submitted: display figure 2, include item 4,5,6,7,8,9 
   - Error: [Error can be occurred](https://github.com/cvn-intern-2017/cus/wiki/Spec-Task-1#16-error)
* Item 4: label for item 5,6,7,8
* Item 5: display created time that 
* Item 6: display original link user shorten URL by clicking 'item 2'
* Item 7: display shorten URL that user can directly click to access original link 
* Item 8: This is browser name that user use to shorten this URL in 'item 1'
* Item 9: click on this item, access to screen 2 (Chart - Analytics Data)

## 1.4 Operations
- When user click input form, the line color changes from gray to green
- Text in item 1 is hidden when user enter any characters into input form
- Click on "Shorten URL", if:
    - [Invalid characters](https://github.com/cvn-intern-2017/cus/wiki/Spec-Task-1#15-validates) are entered
        - Item 3: Link is entered by the user, display the first 64 characters.
        - Item 4: Shorten URL is clicked to access the original link. 
    - Valid characters is entered, [https://github.com/cvn-intern-2017/cus/wiki/Spec-Task-1#11-screen-name-or-function](Figure 2) is displayed below
- Click Item 7: user can directly click to access original link
- Click Item 9: user can access to screen 2 (Chart - Analytics Data)

## 1.5 Validates in Item 1
- The application warn in the case:
    - The string entered only numbers
    - Not contain Hyper Text Transfer Protocol
    - Contain space
    - String length that user input into 'Item 1' longer than 256
## 1.6 Error
- [Validates in Item 1](https://github.com/cvn-intern-2017/cus/wiki/Spec-Task-1#15-validates-in-item-1): Warning when url in Item 1 is invalid
- System will redirect user to page 404:
    - when shorten URL with a invalid key part is accessed in the address bar
    - when key part is not in consist
# 2. Internal Specification
## 2.1 Data
### 2.1.1 Design Database
![](http://i.imgur.com/sf6rcxU.png)
* key_link: is primary key, not duplicate, consists of 6 characters, is generated randomly from [0-9a-zA-Z].

        Example: key_link's value is "aBh4jo"
        Shorten URL: cus.dev.cybozu.xyz/aBh4jo   

* original_link: less than 256 characters.
* created_time: Save time each time the link is created.

### 2.1.2 File SQL
- Filename: config/cus.sql
`-- phpMyAdmin SQL Dump
-- version 4.7.0
-- https://www.phpmyadmin.net/
--
-- Host: 127.0.0.1
-- Generation Time: Jul 19, 2017 at 05:48 AM
-- Server version: 10.1.24-MariaDB
-- PHP Version: 7.1.6

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `cus`
--

-- --------------------------------------------------------

--
-- Table structure for table `access`
--

CREATE TABLE `access` (
  `id` int(11) NOT NULL,
  `key_short_link` char(6) NOT NULL,
  `created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `browser` varchar(256) NOT NULL DEFAULT 'Other'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `access`
--

INSERT INTO `access` (`id`, `key_short_link`, `created_time`, `browser`) VALUES
(1, 'frj78D', '2017-07-19 05:18:02', 'Other'),
(2, 'rfD56g', '2017-07-19 03:46:36', 'Other'),
(3, 'frj78D', '2017-07-19 03:18:17', 'Fire Fox'),
(4, 'frj78D', '2017-07-19 04:15:22', 'Chrome');

-- --------------------------------------------------------

--
-- Table structure for table `url`
--

CREATE TABLE `url` (
  `key_link` char(6) NOT NULL,
  `created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Giá trị này sẽ được chuyển đổi từ múi giờ hiện tại sang UTC trong khi lưu trữ, và sẽ chuyển trở lại múi giờ hiện tại khi lấy dữ liệu ra.',
  `original_link` varchar(256) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `url`
--

INSERT INTO `url` (`key_link`, `created_time`, `original_link`) VALUES
('frj78D', '2017-07-18 18:16:16', 'http://wiki.dev.cybozu.co.jp/pages/viewpage.action?pageId=24617004'),
('rfD56g', '2017-07-18 21:09:14', 'https://bozuman.cybozu.com/k/18936/show#record=16');

--
-- Indexes for dumped tables
--

--
-- Indexes for table `access`
--
ALTER TABLE `access`
  ADD PRIMARY KEY (`id`,`key_short_link`),
  ADD KEY `FK_key6` (`key_short_link`);

--
-- Indexes for table `url`
--
ALTER TABLE `url`
  ADD PRIMARY KEY (`key_link`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `access`
--
ALTER TABLE `access`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=5;
--
-- Constraints for dumped tables
--

--
-- Constraints for table `access`
--
ALTER TABLE `access`
  ADD CONSTRAINT `FK_key6` FOREIGN KEY (`key_short_link`) REFERENCES `url` (`key_link`);
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
`   
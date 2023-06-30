-- phpMyAdmin SQL Dump
-- version 4.8.5
-- https://www.phpmyadmin.net/
--
-- Host: localhost:8889
-- Generation Time: Jun 30, 2023 at 04:43 PM
-- Server version: 5.7.25
-- PHP Version: 7.3.1

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";

--
-- Database: `member_expectation`
--

-- --------------------------------------------------------

--
-- Table structure for table `expected_batting_order`
--

CREATE TABLE `expected_batting_order` (
  `id` int(11) NOT NULL,
  `user_id` int(11) NOT NULL,
  `expectation_id` int(11) NOT NULL,
  `game_detail_id` int(11) NOT NULL,
  `first_hitter` int(11) NOT NULL,
  `secound_hitter` int(11) NOT NULL,
  `third_hitter` int(11) NOT NULL,
  `fourth_hitter` int(11) NOT NULL,
  `fifth_hitter` int(11) NOT NULL,
  `sixth_hitter` int(11) NOT NULL,
  `seventh_hitter` int(11) NOT NULL,
  `eight_hitter` int(11) NOT NULL,
  `ninth_hitter` int(11) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `deleted_flg` tinyint(4) NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `expected_batting_order`
--

INSERT INTO `expected_batting_order` (`id`, `user_id`, `expectation_id`, `game_detail_id`, `first_hitter`, `secound_hitter`, `third_hitter`, `fourth_hitter`, `fifth_hitter`, `sixth_hitter`, `seventh_hitter`, `eight_hitter`, `ninth_hitter`, `created_at`, `updated_at`, `deleted_flg`) VALUES
(1, 0, 1, 1, 36, 31, 18, 32, 22, 35, 39, 30, 15, '2023-06-22 00:00:00', '2023-06-22 10:15:29', 0),
(2, 0, 2, 1, 29, 32, 36, 18, 33, 30, 37, 35, 38, '2023-06-25 00:00:00', '2023-06-25 05:22:20', 0);

-- --------------------------------------------------------

--
-- Table structure for table `expected_position`
--

CREATE TABLE `expected_position` (
  `id` int(11) NOT NULL,
  `user_id` int(11) NOT NULL,
  `expectation_id` int(11) NOT NULL,
  `game_detail_id` int(11) NOT NULL,
  `pitchar` int(11) NOT NULL,
  `catcher` int(11) NOT NULL,
  `first_baseman` int(11) NOT NULL,
  `secound_baseman` int(11) NOT NULL,
  `third_baseman` int(11) NOT NULL,
  `shortstop` int(11) NOT NULL,
  `left_fielder` int(11) NOT NULL,
  `center_fielder` int(11) NOT NULL,
  `right_fielder` int(11) NOT NULL,
  `designated_hitter` int(11) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `deleted_flg` tinyint(4) NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `expected_position`
--

INSERT INTO `expected_position` (`id`, `user_id`, `expectation_id`, `game_detail_id`, `pitchar`, `catcher`, `first_baseman`, `secound_baseman`, `third_baseman`, `shortstop`, `left_fielder`, `center_fielder`, `right_fielder`, `designated_hitter`, `created_at`, `updated_at`, `deleted_flg`) VALUES
(1, 0, 1, 1, 1, 15, 18, 30, 31, 22, 36, 39, 35, 32, '2023-06-22 00:00:00', '2023-06-22 10:23:05', 0),
(2, 0, 2, 1, 1, 18, 32, 29, 30, 33, 38, 36, 35, 37, '2023-06-25 00:00:00', '2023-06-25 05:24:27', 0);

-- --------------------------------------------------------

--
-- Table structure for table `game_detail`
--

CREATE TABLE `game_detail` (
  `id` int(255) NOT NULL,
  `dating` date NOT NULL,
  `day_of_week` int(11) NOT NULL,
  `start_time` varchar(255) NOT NULL,
  `opponent_team_id` int(11) NOT NULL,
  `place` varchar(255) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `deleted_flg` tinyint(4) NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `game_detail`
--

INSERT INTO `game_detail` (`id`, `dating`, `day_of_week`, `start_time`, `opponent_team_id`, `place`, `created_at`, `updated_at`, `deleted_flg`) VALUES
(1, '2023-06-25', 6, '14:00', 2, 'PayPayドーム', '2023-06-25 00:00:00', '2023-06-25 03:17:11', 0),
(2, '2023-06-27', 1, '18:00', 5, 'ベルーナドーム', '2023-06-25 00:00:00', '2023-06-25 03:17:11', 0);

-- --------------------------------------------------------

--
-- Table structure for table `mst_member`
--

CREATE TABLE `mst_member` (
  `id` int(11) NOT NULL,
  `member_name` varchar(255) NOT NULL,
  `back_number` varchar(255) NOT NULL,
  `cerated_at` datetime NOT NULL,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `deleted_flg` tinyint(4) NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `mst_member`
--

INSERT INTO `mst_member` (`id`, `member_name`, `back_number`, `cerated_at`, `updated_at`, `deleted_flg`) VALUES
(1, '山﨑 福也', '11', '2023-06-21 00:00:00', '2023-06-21 14:37:19', 0),
(2, '山下 舜平太', '12', '2023-06-21 00:00:00', '2023-06-21 14:37:19', 0),
(5, '宮城 大弥', '13', '2023-06-21 00:00:00', '2023-06-21 14:39:42', 0),
(6, '平野 佳寿', '16', '2023-06-21 00:00:00', '2023-06-21 14:39:42', 0),
(7, '曽谷 龍平', '17', '2023-06-21 00:00:00', '2023-06-21 14:39:42', 0),
(8, '山本 由伸', '18', '2023-06-21 00:00:00', '2023-06-21 14:39:42', 0),
(9, '山岡 泰輔', '19', '2023-06-21 00:00:00', '2023-06-21 14:39:42', 0),
(15, '若月 健矢', '2', '2023-06-21 00:00:00', '2023-06-21 14:52:46', 0),
(18, '森 友哉', '4', '2023-06-21 00:00:00', '2023-06-21 14:52:48', 0),
(20, '福永 奨', '32', '0000-00-00 00:00:00', '2023-06-21 14:53:24', 0),
(22, '安達 了一', '3', '2023-06-21 00:00:00', '2023-06-21 14:54:21', 0),
(23, '石岡 諒太', '00', '2023-06-21 00:00:00', '2023-06-21 14:54:23', 0),
(25, '西野 真弘', '5', '0000-00-00 00:00:00', '2023-06-21 14:56:54', 0),
(29, '大城 滉二', '10', '2023-06-21 00:00:00', '2023-06-21 14:56:54', 0),
(30, '西野 真弘', '5', '0000-00-00 00:00:00', '2023-06-21 14:56:57', 0),
(31, '宗 佑磨', '6', '0000-00-00 00:00:00', '2023-06-21 14:56:57', 0),
(32, 'ゴンザレス', '8', '2023-06-21 00:00:00', '2023-06-21 14:56:57', 0),
(33, '野口 智哉', '9', '0000-00-00 00:00:00', '2023-06-21 14:56:57', 0),
(34, '大城 滉二', '10', '2023-06-21 00:00:00', '2023-06-21 14:56:57', 0),
(35, '渡部 遼人', '0', '2023-06-21 00:00:00', '2023-06-21 15:02:23', 0),
(36, '福田 周平', '1', '2023-06-21 00:00:00', '2023-06-21 15:02:23', 0),
(37, '元 謙大', '27', '2023-06-21 00:00:00', '2023-06-21 15:02:23', 0),
(38, '杉澤 龍', '33', '2023-06-21 00:00:00', '2023-06-21 15:02:23', 0),
(39, '来田 涼斗', '38', '2023-06-21 00:00:00', '2023-06-21 15:02:23', 0);

-- --------------------------------------------------------

--
-- Table structure for table `mst_team`
--

CREATE TABLE `mst_team` (
  `id` int(11) NOT NULL,
  `name` varchar(255) NOT NULL,
  `formal_name` varchar(255) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `deleted_at` tinyint(4) NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `mst_team`
--

INSERT INTO `mst_team` (`id`, `name`, `formal_name`, `created_at`, `updated_at`, `deleted_at`) VALUES
(1, 'オリックス', 'オリックスバファローズ', '2023-06-25 00:00:00', '2023-06-25 04:13:25', 0),
(2, 'ソフトバンク', '福岡ソフトバンクホークス', '2023-06-25 00:00:00', '2023-06-25 04:13:25', 0),
(5, '西武', '埼玉西武ラインオンズ', '2023-06-25 00:00:00', '2023-06-25 04:14:19', 0),
(6, '楽天', '東北楽天ゴールデンイーグルス', '2023-06-25 00:00:00', '2023-06-25 04:14:19', 0);

--
-- Indexes for dumped tables
--

--
-- Indexes for table `expected_batting_order`
--
ALTER TABLE `expected_batting_order`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `expected_position`
--
ALTER TABLE `expected_position`
  ADD KEY `id` (`id`);

--
-- Indexes for table `game_detail`
--
ALTER TABLE `game_detail`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `mst_member`
--
ALTER TABLE `mst_member`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `mst_team`
--
ALTER TABLE `mst_team`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `expected_batting_order`
--
ALTER TABLE `expected_batting_order`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;

--
-- AUTO_INCREMENT for table `expected_position`
--
ALTER TABLE `expected_position`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;

--
-- AUTO_INCREMENT for table `game_detail`
--
ALTER TABLE `game_detail`
  MODIFY `id` int(255) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;

--
-- AUTO_INCREMENT for table `mst_member`
--
ALTER TABLE `mst_member`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=40;

--
-- AUTO_INCREMENT for table `mst_team`
--
ALTER TABLE `mst_team`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=7;
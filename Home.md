Welcome to the portfolio-BackEnd wiki!
-- phpMyAdmin SQL Dump
-- version 4.8.4
-- https://www.phpmyadmin.net/
--
-- Host: bohycyk9rnx7vwg0js2w-mysql.services.clever-cloud.com:3306
-- Generation Time: Jun 30, 2023 at 06:41 PM
-- Server version: 8.0.15-5
-- PHP Version: 7.2.34

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `bohycyk9rnx7vwg0js2w`
--
CREATE DATABASE IF NOT EXISTS `bohycyk9rnx7vwg0js2w` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `bohycyk9rnx7vwg0js2w`;

-- --------------------------------------------------------

--
-- Table structure for table `educacion`
--

CREATE TABLE `educacion` (
  `id` bigint(20) NOT NULL,
  `estado` varchar(255) DEFAULT NULL,
  `fecha_desde` varchar(255) DEFAULT NULL,
  `fecha_hasta` varchar(255) DEFAULT NULL,
  `nombre` varchar(255) DEFAULT NULL,
  `titulo` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `educacion`
--

INSERT INTO `educacion` (`id`, `estado`, `fecha_desde`, `fecha_hasta`, `nombre`, `titulo`) VALUES
(1, 'Finalizado', '2014-04-03', '2014-12-19', 'Colegio Modelo Abraham Lincoln', 'Gestión y Administración de Pymes'),
(2, 'Finalizado', '01/06/2022', '26/08/2022', 'Argentina Programa', 'Se programar'),
(3, 'Finalizado', '04/11/2022', '25/11/2022', 'Taller de Lideres', 'Comunicacion Efectiva'),
(4, 'Finalizado', '2022-10-17', '2023-05-15', 'Argentina Programa', 'Yo progamo');

-- --------------------------------------------------------

--
-- Table structure for table `educacion_seq`
--

CREATE TABLE `educacion_seq` (
  `next_val` bigint(20) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `educacion_seq`
--

INSERT INTO `educacion_seq` (`next_val`) VALUES
(101);

-- --------------------------------------------------------

--
-- Table structure for table `experiencia`
--

CREATE TABLE `experiencia` (
  `id` bigint(20) NOT NULL,
  `descripcion` varchar(255) DEFAULT NULL,
  `empresa` varchar(255) DEFAULT NULL,
  `fecha_desde` varchar(255) DEFAULT NULL,
  `fecha_hasta` varchar(255) DEFAULT NULL,
  `puesto` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `experiencia`
--

INSERT INTO `experiencia` (`id`, `descripcion`, `empresa`, `fecha_desde`, `fecha_hasta`, `puesto`) VALUES
(1, 'Atencion telefónica. Gestion de consultas, reclamos y asesoramiento', 'Banelco', '2016-08-01', '2021-12-31', 'Operadora'),
(2, 'Capacitacion, control de calidad de atencion, monitoreo y seguimiento', 'Banelco', '03/01/2022', '30/12/2022', 'Analista de Calidad'),
(3, 'Gestión, análisis y control del sector de seguros', 'American Express', '02/01/2023', '20/05/2023', 'Supervisora');

-- --------------------------------------------------------

--
-- Table structure for table `experiencia_seq`
--

CREATE TABLE `experiencia_seq` (
  `next_val` bigint(20) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `experiencia_seq`
--

INSERT INTO `experiencia_seq` (`next_val`) VALUES
(101);

-- --------------------------------------------------------

--
-- Table structure for table `proyecto`
--

CREATE TABLE `proyecto` (
  `id` bigint(20) NOT NULL,
  `descripcion` varchar(255) DEFAULT NULL,
  `nombre` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `proyecto`
--

INSERT INTO `proyecto` (`id`, `descripcion`, `nombre`) VALUES
(1, 'Simulador de app bancaria con Javascript', 'Proyecto Homebanking'),
(2, 'Proyecto integrador con Angular, Java y MySQL', 'Portfolio');

-- --------------------------------------------------------

--
-- Table structure for table `proyecto_seq`
--

CREATE TABLE `proyecto_seq` (
  `next_val` bigint(20) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `proyecto_seq`
--

INSERT INTO `proyecto_seq` (`next_val`) VALUES
(101);

-- --------------------------------------------------------

--
-- Table structure for table `tecnologia`
--

CREATE TABLE `tecnologia` (
  `id` bigint(20) NOT NULL,
  `nivel` varchar(255) DEFAULT NULL,
  `nombre` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `tecnologia`
--

INSERT INTO `tecnologia` (`id`, `nivel`, `nombre`) VALUES
(1, 'Intermedio', 'HTML'),
(2, 'Intermedio', 'CSS'),
(4, 'Intermedio', 'Javascript'),
(5, 'Principiante', 'Angular'),
(6, 'Principiante', 'Java'),
(7, 'Principiante', 'Spring Boot'),
(8, 'Principiante', 'MySQL');

-- --------------------------------------------------------

--
-- Table structure for table `tecnologia_seq`
--

CREATE TABLE `tecnologia_seq` (
  `next_val` bigint(20) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `tecnologia_seq`
--

INSERT INTO `tecnologia_seq` (`next_val`) VALUES
(101);

-- --------------------------------------------------------

--
-- Table structure for table `usuario`
--

CREATE TABLE `usuario` (
  `id` bigint(20) NOT NULL,
  `mail` varchar(255) DEFAULT NULL,
  `nombre` varchar(255) DEFAULT NULL,
  `password` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `usuario`
--

INSERT INTO `usuario` (`id`, `mail`, `nombre`, `password`) VALUES
(1, 'giuliana_gp_35@hotmail.com', 'Giuliana Paz', 'Ap2023+');

-- --------------------------------------------------------

--
-- Table structure for table `usuario_seq`
--

CREATE TABLE `usuario_seq` (
  `next_val` bigint(20) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `usuario_seq`
--

INSERT INTO `usuario_seq` (`next_val`) VALUES
(1);

--
-- Indexes for dumped tables
--

--
-- Indexes for table `educacion`
--
ALTER TABLE `educacion`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `experiencia`
--
ALTER TABLE `experiencia`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `proyecto`
--
ALTER TABLE `proyecto`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `tecnologia`
--
ALTER TABLE `tecnologia`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `usuario`
--
ALTER TABLE `usuario`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `educacion`
--
ALTER TABLE `educacion`
  MODIFY `id` bigint(20) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=10;

--
-- AUTO_INCREMENT for table `experiencia`
--
ALTER TABLE `experiencia`
  MODIFY `id` bigint(20) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=5;

--
-- AUTO_INCREMENT for table `proyecto`
--
ALTER TABLE `proyecto`
  MODIFY `id` bigint(20) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=7;

--
-- AUTO_INCREMENT for table `tecnologia`
--
ALTER TABLE `tecnologia`
  MODIFY `id` bigint(20) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=16;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

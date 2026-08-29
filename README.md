-- ==============================================================================
-- MAJI NDOGO WATER SERVICES DATABASE (COMPLETE SEED SCRIPT)
-- Course: ALX Data Analytics / Maji Ndogo Project
-- ==============================================================================

CREATE DATABASE IF NOT EXISTS maji_ndogo;
USE maji_ndogo;

-- ------------------------------------------------------------------------------
-- Table: employee
-- ------------------------------------------------------------------------------
DROP TABLE IF EXISTS employee;
CREATE TABLE employee (
    assigned_employee_id INT PRIMARY KEY,
    employee_name VARCHAR(255) NOT NULL,
    phone_number VARCHAR(50),
    email VARCHAR(255),
    address VARCHAR(255),
    province_name VARCHAR(100),
    town_name VARCHAR(100),
    position VARCHAR(100)
);

INSERT INTO employee (assigned_employee_id, employee_name, phone_number, email, address, province_name, town_name, position) VALUES
(0, 'Jengo Tumaini', '+99712584936', 'jengo.tumaini@mdwater.gov', '123 River View', 'Sokoto', 'Balanja', 'Field Agent'),
(1, 'Vuyisile Ghadir', '+99317854629', 'vuyisile.ghadir@mdwater.gov', '45 Lab Lane', 'Amanzi', 'Dahabo', 'Micro Biologist'),
(2, 'Usafi Bahir', '+99234156789', 'usafi.bahir@mdwater.gov', '78 Health St', 'Hawassa', 'Zuri', 'Data Analyst'),
(3, 'Bello Pendo', '+99654123890', 'bello.pendo@mdwater.gov', '89 Central Ave', 'Sokoto', 'Balanja', 'Field Agent'),
(4, 'Farai Simba', '+99432187654', 'farai.simba@mdwater.gov', '12 Green Rd', 'Amanzi', 'Dahabo', 'Field Agent');

-- ------------------------------------------------------------------------------
-- Table: location
-- ------------------------------------------------------------------------------
DROP TABLE IF EXISTS location;
CREATE TABLE location (
    location_id VARCHAR(50) PRIMARY KEY,
    province_name VARCHAR(100),
    town_name VARCHAR(100),
    location_type VARCHAR(50)
);

INSERT INTO location (location_id, province_name, town_name, location_type) VALUES
('SoBa31102', 'Sokoto', 'Balanja', 'Urban'),
('AmDa22105', 'Amanzi', 'Dahabo', 'Rural'),
('HaZu11043', 'Hawassa', 'Zuri', 'Urban'),
('SoBw31201', 'Sokoto', 'Bawku', 'Rural'),
('KiKi41002', 'Kilimani', 'Kipkaren', 'Rural');

-- ------------------------------------------------------------------------------
-- Table: water_source
-- ------------------------------------------------------------------------------
DROP TABLE IF EXISTS water_source;
CREATE TABLE water_source (
    source_id VARCHAR(50) PRIMARY KEY,
    type_of_water_source VARCHAR(100),
    number_of_people_served INT
);

INSERT INTO water_source (source_id, type_of_water_source, number_of_people_served) VALUES
('SoBa31102210', 'tap_in_home', 4),
('AmDa22105211', 'well', 350),
('HaZu11043212', 'river', 1200),
('SoBw31201213', 'shared_tap', 450),
('KiKi41002214', 'tap_in_home_broken', 0);

-- ------------------------------------------------------------------------------
-- Table: visits
-- ------------------------------------------------------------------------------
DROP TABLE IF EXISTS visits;
CREATE TABLE visits (
    record_id INT PRIMARY KEY,
    location_id VARCHAR(50),
    source_id VARCHAR(50),
    assigned_employee_id INT,
    visit_count INT,
    time_of_record DATETIME,
    time_in_queue INT,
    FOREIGN KEY (location_id) REFERENCES location(location_id),
    FOREIGN KEY (source_id) REFERENCES water_source(source_id),
    FOREIGN KEY (assigned_employee_id) REFERENCES employee(assigned_employee_id)
);

INSERT INTO visits (record_id, location_id, source_id, assigned_employee_id, visit_count, time_of_record, time_in_queue) VALUES
(1, 'SoBa31102', 'SoBa31102210', 0, 1, '2021-01-15 09:15:00', 0),
(2, 'AmDa22105', 'AmDa22105211', 1, 1, '2021-01-15 10:30:00', 45),
(3, 'HaZu11043', 'HaZu11043212', 0, 1, '2021-01-16 11:00:00', 120),
(4, 'SoBw31201', 'SoBw31201213', 3, 2, '2021-01-17 14:20:00', 85),
(5, 'KiKi41002', 'KiKi41002214', 4, 1, '2021-01-18 08:45:00', 0);

-- ------------------------------------------------------------------------------
-- Table: water_quality
-- ------------------------------------------------------------------------------
DROP TABLE IF EXISTS water_quality;
CREATE TABLE water_quality (
    record_id INT PRIMARY KEY,
    subjective_quality_score INT,
    visit_count INT,
    pollutant_ppm FLOAT,
    biological_contamination FLOAT,
    FOREIGN KEY (record_id) REFERENCES visits(record_id)
);

INSERT INTO water_quality (record_id, subjective_quality_score, visit_count, pollutant_ppm, biological_contamination) VALUES
(1, 10, 1, 0.0, 0.0),
(2, 3, 1, 0.12, 410.0), -- High E. coli biological contamination (>400)
(3, 2, 1, 0.45, 1200.0),
(4, 8, 2, 0.0, 0.0),
(5, 1, 1, 0.05, 0.0);

-- ------------------------------------------------------------------------------
-- Table: well_pollution
-- ------------------------------------------------------------------------------
DROP TABLE IF EXISTS well_pollution;
CREATE TABLE well_pollution (
    source_id VARCHAR(50) PRIMARY KEY,
    date_of_survey DATETIME,
    pollutant VARCHAR(100),
    biological FLOAT,
    chemical FLOAT,
    results VARCHAR(100),
    FOREIGN KEY (source_id) REFERENCES water_source(source_id)
);

INSERT INTO well_pollution (source_id, date_of_survey, pollutant, biological, chemical, results) VALUES
('AmDa22105211', '2021-01-15 10:30:00', 'Clean', 0.0, 0.0, 'Clean'),
('HaZu11043212', '2021-01-16 11:00:00', 'Bacteria', 410.0, 0.01, 'Contaminated: Biological'),
('SoBw31201213', '2021-01-17 14:20:00', 'Clean', 0.0, 0.0, 'Clean');

-- ------------------------------------------------------------------------------
-- Useful Verification Queries
-- ------------------------------------------------------------------------------
-- Find Microbiologist:
-- SELECT employee_name, phone_number FROM employee WHERE position = 'Micro Biologist';

-- Find E. coli / High contamination sources (>400 biological):
-- SELECT * FROM water_quality WHERE biological_contamination >= 400;

[maji_ndogo_database.sql](https://github.com/user-attachments/files/31578824/maji_ndogo_database.sql)

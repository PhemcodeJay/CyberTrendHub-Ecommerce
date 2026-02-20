# CyberTrendHub E-Commerce

## Overview
A PHP e-commerce platform (CyberTrendHub) for digital and physical products with dropshipping support. Originally built for MySQL/MariaDB, converted to PostgreSQL for Replit compatibility.

## Project Architecture
- **Language**: PHP 8.2
- **Database**: PostgreSQL (converted from MySQL)
- **Server**: PHP built-in development server on port 5000
- **Frontend**: Bootstrap-based responsive HTML with PHP templating
- **Admin Panel**: Located at `/admin/` with AdminLTE dashboard

## Key Files
- `admin/inc/config.php` - Database connection config (PostgreSQL via env vars)
- `admin/inc/functions.php` - Helper functions (get_ai_id, get_next_id for PostgreSQL sequences)
- `admin/inc/CSRF_Protect.php` - CSRF protection
- `header.php` - Main site header/nav (includes config)
- `footer.php` - Main site footer
- `index.php` - Homepage
- `DATABASE FILE/cybertrendhub.sql` - Original MySQL dump (reference only)
- `migrate.php` - MySQL-to-PostgreSQL migration script

## Database
- Uses Replit's built-in PostgreSQL database
- Connection via environment variables: PGHOST, PGPORT, PGDATABASE, PGUSER, PGPASSWORD
- 32 tables (tbl_color, tbl_country, tbl_customer, tbl_product, etc.)

## Recent Changes
- 2026-02-20: Converted from MySQL to PostgreSQL
- 2026-02-20: Fixed `SHOW TABLE STATUS` calls to use PostgreSQL sequences
- 2026-02-20: Fixed session_start() warnings in header.php
- 2026-02-20: Cleaned up `\r\n` in tbl_settings data

-- ============================================
-- MALEDA GEBEYA - E-Commerce Database Schema
-- ============================================

CREATE DATABASE IF NOT EXISTS ecommerce_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE ecommerce_db;

-- ============================================
-- CATEGORIES TABLE
-- ============================================
CREATE TABLE IF NOT EXISTS categories (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  slug VARCHAR(100) NOT NULL UNIQUE,
  icon VARCHAR(50) DEFAULT 'shopping_bag',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ============================================
-- USERS TABLE
-- ============================================
CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  role ENUM('user', 'admin') DEFAULT 'user',
  phone VARCHAR(20) DEFAULT NULL,
  address TEXT DEFAULT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ============================================
-- PRODUCTS TABLE
-- ============================================
CREATE TABLE IF NOT EXISTS products (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  description TEXT DEFAULT NULL,
  price DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
  original_price DECIMAL(10, 2) DEFAULT NULL,
  stock INT NOT NULL DEFAULT 0,
  category VARCHAR(100) DEFAULT NULL,
  image VARCHAR(500) DEFAULT 'https://picsum.photos/400/400',
  featured TINYINT(1) DEFAULT 0,
  rating DECIMAL(3,2) DEFAULT 4.00,
  review_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ============================================
-- ORDERS TABLE
-- ============================================
CREATE TABLE IF NOT EXISTS orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_number VARCHAR(50) NOT NULL UNIQUE,
  user_id INT NOT NULL,
  total DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
  status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending',
  shipping_address TEXT DEFAULT NULL,
  payment_method VARCHAR(50) DEFAULT 'cash',
  notes TEXT DEFAULT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- ============================================
-- ORDER ITEMS TABLE
-- ============================================
CREATE TABLE IF NOT EXISTS order_items (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_id INT NOT NULL,
  product_id INT NOT NULL,
  product_name VARCHAR(200) NOT NULL,
  quantity INT NOT NULL DEFAULT 1,
  price DECIMAL(10, 2) NOT NULL,
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE
);

-- ============================================
-- SEED DATA - CATEGORIES
-- ============================================
INSERT INTO categories (name, slug, icon) VALUES
('Clothing', 'clothing', 'checkroom'),
('Shoes', 'shoes', 'hiking'),
('Electronics', 'electronics', 'devices'),
('Books', 'books', 'menu_book'),
('Home & Kitchen', 'home-kitchen', 'kitchen'),
('Sports', 'sports', 'sports_soccer'),
('Beauty', 'beauty', 'spa'),
('Toys', 'toys', 'toys')
ON DUPLICATE KEY UPDATE name=VALUES(name);

-- ============================================
-- SEED DATA - ADMIN USER (password: admin123)
-- ============================================
INSERT INTO users (name, email, password, role) VALUES
('Admin User', 'admin@maledagebeya.com', MD5('admin123'), 'admin'),
('John Doe', 'john@example.com', MD5('user123'), 'user'),
('Jane Smith', 'jane@example.com', MD5('user123'), 'user')
ON DUPLICATE KEY UPDATE name=VALUES(name);

-- ============================================
-- SEED DATA - PRODUCTS
-- ============================================
INSERT INTO products (name, description, price, original_price, stock, category, image, featured, rating, review_count) VALUES
('Classic White T-Shirt', 'Premium cotton unisex t-shirt, comfortable for everyday wear.', 19.99, 29.99, 150, 'Clothing', 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=400', 1, 4.5, 128),
('Slim Fit Jeans', 'Modern slim fit denim jeans, available in multiple sizes.', 49.99, 69.99, 80, 'Clothing', 'https://images.unsplash.com/photo-1542272604-787c3835535d?w=400', 1, 4.3, 95),
('Running Sneakers', 'Lightweight running shoes with superior cushioning.', 89.99, 120.00, 45, 'Shoes', 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400', 1, 4.7, 210),
('Leather Oxford Shoes', 'Classic leather oxford shoes for formal occasions.', 129.99, NULL, 30, 'Shoes', 'https://images.unsplash.com/photo-1533867617858-e7b97e060509?w=400', 0, 4.4, 67),
('Wireless Bluetooth Headphones', 'Noise-cancelling over-ear headphones with 30hr battery life.', 149.99, 199.99, 60, 'Electronics', 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400', 1, 4.6, 342),
('Smartphone Stand & Charger', '3-in-1 wireless charger stand for phone, watch and earbuds.', 39.99, 55.00, 90, 'Electronics', 'https://images.unsplash.com/photo-1586816001966-79b736744398?w=400', 0, 4.2, 88),
('Laptop Backpack', 'Water-resistant backpack with USB charging port, fits 15" laptop.', 59.99, 79.99, 120, 'Electronics', 'https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=400', 1, 4.5, 156),
('The Alchemist - Paperback', 'Paulo Coelho\'s masterpiece about following your dreams.', 12.99, NULL, 200, 'Books', 'https://images.unsplash.com/photo-1544947950-fa07a98d237f?w=400', 0, 4.8, 520),
('Atomic Habits', 'James Clear\'s #1 NYT bestseller on building good habits.', 15.99, 18.99, 175, 'Books', 'https://images.unsplash.com/photo-1589829085413-56de8ae18c73?w=400', 1, 4.9, 680),
('Stainless Steel Water Bottle', '32oz insulated bottle, keeps drinks cold 24hrs or hot 12hrs.', 24.99, 34.99, 300, 'Home & Kitchen', 'https://images.unsplash.com/photo-1602143407151-7111542de6e8?w=400', 0, 4.6, 432),
('Yoga Mat Pro', 'Non-slip 6mm thick yoga mat with alignment lines.', 34.99, 49.99, 85, 'Sports', 'https://images.unsplash.com/photo-1601925260368-ae2f83cf8b7f?w=400', 1, 4.4, 198),
('Floral Summer Dress', 'Light breathable floral dress, perfect for summer outings.', 44.99, 65.00, 70, 'Clothing', 'https://images.unsplash.com/photo-1572804013309-59a88b7e92f1?w=400', 1, 4.3, 143)
ON DUPLICATE KEY UPDATE name=VALUES(name);

-- ============================================
-- SEED DATA - SAMPLE ORDERS
-- ============================================
INSERT INTO orders (order_number, user_id, total, status, shipping_address) VALUES
('ORD-20240101-1001', 2, 259.97, 'delivered', '123 Main St, Addis Ababa'),
('ORD-20240115-1002', 3, 89.99, 'shipped', '456 Oak Ave, Bahir Dar'),
('ORD-20240120-1003', 2, 149.99, 'processing', '123 Main St, Addis Ababa'),
('ORD-20240125-1004', 3, 44.99, 'pending', '456 Oak Ave, Bahir Dar')
ON DUPLICATE KEY UPDATE order_number=VALUES(order_number);

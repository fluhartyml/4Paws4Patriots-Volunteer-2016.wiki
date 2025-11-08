# Technical Details

This page provides comprehensive technical documentation for the 4 Paws 4 Patriots Volunteer Website Redesign project, including architecture, technology stack, implementation details, and technical decisions.

## Table of Contents

- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Front-End Implementation](#front-end-implementation)
- [Back-End Implementation](#back-end-implementation)
- [Database Design](#database-design)
- [API Integration](#api-integration)
- [Security Implementation](#security-implementation)
- [Performance Optimization](#performance-optimization)
- [Hosting & Infrastructure](#hosting--infrastructure)
- [Third-Party Services](#third-party-services)
- [Technical Challenges & Solutions](#technical-challenges--solutions)

## Technology Stack

### Core Technologies (2016)

**Front-End**
- **HTML5** - Semantic markup and structure
- **CSS3** - Styling, animations, responsive design
- **JavaScript (ES5/ES6)** - Client-side interactivity
- **Bootstrap 3.3.x** - Front-end framework
- **jQuery 2.x/3.x** - DOM manipulation and utilities

**Back-End**
- **PHP 5.6+** - Server-side scripting
- **MySQL 5.6+** - Database management (if database used)
- **Apache 2.4** - Web server
- **.htaccess** - URL rewriting and configuration

**Version Control**
- **Git** - Version control system
- **GitHub** - Repository hosting

**Development Tools**
- **Text Editor** - Sublime Text 3, Atom, or Visual Studio Code
- **Task Runner** - Gulp or Grunt (optional)
- **Package Manager** - npm and/or Bower
- **CSS Preprocessor** - Sass/SCSS (optional)

### Framework Versions

**Bootstrap 3.3.7**
```html
<!-- CSS -->
<link rel="stylesheet" href="css/bootstrap.min.css">

<!-- JavaScript -->
<script src="js/vendor/jquery.min.js"></script>
<script src="js/vendor/bootstrap.min.js"></script>
```

**jQuery 2.2.4 or 3.1.1**
```html
<!-- jQuery 2.x (for IE 9-11 support) -->
<script src="https://code.jquery.com/jquery-2.2.4.min.js"></script>

<!-- OR jQuery 3.x (modern browsers) -->
<script src="https://code.jquery.com/jquery-3.1.1.min.js"></script>
```

### Browser Support Matrix

| Browser | Version | Support Level |
|---------|---------|---------------|
| Chrome | 50+ | Full support |
| Firefox | 45+ | Full support |
| Safari | 9+ | Full support |
| Edge | 13+ | Full support |
| IE 11 | 11 | Full support with polyfills |
| IE 10 | 10 | Limited support |
| iOS Safari | 9+ | Full support |
| Chrome Mobile | Latest | Full support |

## Architecture

### Application Architecture

**Multi-Page Application (MPA)**
```
Traditional server-rendered multi-page application
- Each page loads a complete HTML document
- Server-side page generation with PHP includes
- Progressive enhancement with JavaScript
- SEO-friendly by default
```

**Architecture Pattern**
```
┌─────────────────────────────────────────┐
│           Client Browser                │
│  ┌────────────────────────────────┐    │
│  │  HTML/CSS/JavaScript           │    │
│  │  Bootstrap Framework            │    │
│  │  jQuery Library                 │    │
│  └────────────────────────────────┘    │
└─────────────────┬───────────────────────┘
                  │
                  │ HTTP/HTTPS
                  │
┌─────────────────▼───────────────────────┐
│           Web Server (Apache)           │
│  ┌────────────────────────────────┐    │
│  │  PHP Scripts                    │    │
│  │  Form Processing                │    │
│  │  Email Handling                 │    │
│  │  Session Management             │    │
│  └────────────┬───────────────────┘    │
└───────────────┼─────────────────────────┘
                │
                │ SQL Queries (if DB used)
                │
┌───────────────▼─────────────────────────┐
│           MySQL Database                │
│  ┌────────────────────────────────┐    │
│  │  Contact Submissions            │    │
│  │  Volunteer Applications         │    │
│  │  Newsletter Subscribers         │    │
│  └────────────────────────────────┘    │
└─────────────────────────────────────────┘
```

### File Structure Architecture

**Modular Organization**
```
Site Root/
├── Public HTML Files
│   ├── index.html (or index.php)
│   ├── about.html
│   ├── programs.html
│   └── ...
├── Assets
│   ├── css/
│   ├── js/
│   ├── images/
│   └── fonts/
├── Includes (PHP)
│   ├── header.php
│   ├── footer.php
│   └── navigation.php
└── Forms/Processing
    ├── contact.php
    ├── volunteer.php
    └── donation.php
```

### Component Architecture

**Reusable Components**
- **Header** - Logo, navigation, CTA
- **Footer** - Links, social, copyright
- **Navigation** - Primary menu, mobile menu
- **Forms** - Contact, volunteer, donation
- **Cards** - Success stories, programs
- **Modals** - Donation popup, image lightbox
- **Buttons** - Primary, secondary, link styles

## Front-End Implementation

### HTML5 Structure

**Semantic Markup**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="description" content="4 Paws 4 Patriots provides service dogs to veterans">
    <title>4 Paws 4 Patriots - Service Dogs for Veterans</title>

    <!-- Favicon -->
    <link rel="icon" type="image/png" href="images/favicon.png">

    <!-- CSS -->
    <link rel="stylesheet" href="css/normalize.css">
    <link rel="stylesheet" href="css/bootstrap.min.css">
    <link rel="stylesheet" href="css/main.css">
    <link rel="stylesheet" href="css/responsive.css">

    <!-- Open Graph for social sharing -->
    <meta property="og:title" content="4 Paws 4 Patriots">
    <meta property="og:description" content="Service dogs for veterans">
    <meta property="og:image" content="images/og-image.jpg">
    <meta property="og:url" content="https://4paws4patriots.org">

    <!-- HTML5 shim for IE8 support -->
    <!--[if lt IE 9]>
        <script src="js/vendor/html5shiv.min.js"></script>
        <script src="js/vendor/respond.min.js"></script>
    <![endif]-->
</head>
<body>
    <!-- Skip to main content for accessibility -->
    <a href="#main-content" class="skip-link">Skip to main content</a>

    <header role="banner">
        <!-- Header content -->
    </header>

    <nav role="navigation" aria-label="Main navigation">
        <!-- Navigation content -->
    </nav>

    <main id="main-content" role="main">
        <!-- Main content -->
    </main>

    <footer role="contentinfo">
        <!-- Footer content -->
    </footer>

    <!-- JavaScript -->
    <script src="js/vendor/jquery.min.js"></script>
    <script src="js/vendor/bootstrap.min.js"></script>
    <script src="js/main.js"></script>
</body>
</html>
```

### CSS Implementation

**Responsive Grid System (Bootstrap)**
```html
<div class="container">
    <div class="row">
        <div class="col-xs-12 col-sm-6 col-md-4">
            <!-- Column content -->
        </div>
        <div class="col-xs-12 col-sm-6 col-md-4">
            <!-- Column content -->
        </div>
        <div class="col-xs-12 col-sm-12 col-md-4">
            <!-- Column content -->
        </div>
    </div>
</div>
```

**Custom CSS Architecture**
```css
/* ==========================================================================
   Main CSS File Organization
   ========================================================================== */

/* 1. CSS Variables (if using preprocessor) */
$primary-color: #003366;
$secondary-color: #CC0000;
$text-color: #333333;
$font-main: 'Open Sans', sans-serif;

/* 2. Base Styles */
* {
    box-sizing: border-box;
}

html {
    font-size: 16px;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
}

body {
    font-family: 'Open Sans', Arial, sans-serif;
    font-size: 1rem;
    line-height: 1.6;
    color: #333333;
    background: #ffffff;
}

/* 3. Typography */
h1, h2, h3, h4, h5, h6 {
    font-family: 'Montserrat', Arial, sans-serif;
    font-weight: 700;
    line-height: 1.2;
    margin-top: 0;
}

h1 { font-size: 2.5rem; }
h2 { font-size: 2rem; }
h3 { font-size: 1.75rem; }

/* 4. Layout Components */
.site-header {
    background: #003366;
    color: #ffffff;
    padding: 1rem 0;
}

.site-footer {
    background: #1a1a1a;
    color: #ffffff;
    padding: 3rem 0 1rem;
    margin-top: 4rem;
}

/* 5. UI Components */
.btn-primary {
    background: #CC0000;
    color: #ffffff;
    border: none;
    padding: 0.75rem 2rem;
    font-size: 1.125rem;
    font-weight: 600;
    border-radius: 4px;
    transition: background 0.2s ease;
}

.btn-primary:hover {
    background: #990000;
}

/* 6. Page-Specific Styles */
.homepage-hero {
    background-size: cover;
    background-position: center;
    min-height: 500px;
    display: flex;
    align-items: center;
    justify-content: center;
}

/* 7. Utilities */
.text-center { text-align: center; }
.mt-4 { margin-top: 2rem; }
.mb-4 { margin-bottom: 2rem; }

/* 8. Media Queries (Mobile-First) */
@media (min-width: 768px) {
    h1 { font-size: 3rem; }

    .homepage-hero {
        min-height: 600px;
    }
}

@media (min-width: 1024px) {
    h1 { font-size: 3.5rem; }

    .homepage-hero {
        min-height: 700px;
    }
}
```

### JavaScript Implementation

**Main JavaScript File**
```javascript
/**
 * 4 Paws 4 Patriots - Main JavaScript
 */
(function($) {
    'use strict';

    // Document ready
    $(document).ready(function() {

        // Initialize components
        initNavigation();
        initForms();
        initModals();
        initCarousels();
        initScrollEffects();

    });

    /**
     * Navigation functionality
     */
    function initNavigation() {
        // Mobile menu toggle
        $('.mobile-menu-toggle').on('click', function(e) {
            e.preventDefault();
            $('.main-navigation').toggleClass('is-open');
            $(this).toggleClass('is-active');
        });

        // Smooth scroll for anchor links
        $('a[href^="#"]').on('click', function(e) {
            var target = $(this.getAttribute('href'));
            if (target.length) {
                e.preventDefault();
                $('html, body').stop().animate({
                    scrollTop: target.offset().top - 80
                }, 800);
            }
        });

        // Sticky header on scroll
        var header = $('.site-header');
        var headerHeight = header.outerHeight();

        $(window).on('scroll', function() {
            if ($(window).scrollTop() > headerHeight) {
                header.addClass('is-sticky');
            } else {
                header.removeClass('is-sticky');
            }
        });
    }

    /**
     * Form validation and processing
     */
    function initForms() {
        // Contact form validation
        $('#contact-form').validate({
            rules: {
                name: {
                    required: true,
                    minlength: 2
                },
                email: {
                    required: true,
                    email: true
                },
                message: {
                    required: true,
                    minlength: 10
                }
            },
            messages: {
                name: 'Please enter your name',
                email: 'Please enter a valid email address',
                message: 'Please enter a message (at least 10 characters)'
            },
            submitHandler: function(form) {
                // AJAX form submission
                $.ajax({
                    url: $(form).attr('action'),
                    type: 'POST',
                    data: $(form).serialize(),
                    dataType: 'json',
                    success: function(response) {
                        if (response.success) {
                            showMessage('success', response.message);
                            form.reset();
                        } else {
                            showMessage('error', response.message);
                        }
                    },
                    error: function() {
                        showMessage('error', 'An error occurred. Please try again.');
                    }
                });
                return false;
            }
        });

        // Donation form
        $('#donation-form').on('submit', function(e) {
            var amount = $('#donation-amount').val();
            var recurring = $('#donation-recurring').is(':checked');

            if (amount < 5) {
                e.preventDefault();
                alert('Minimum donation amount is $5');
                return false;
            }

            // Process donation through payment gateway
            // (Implementation depends on payment processor)
        });

        // Preset donation amounts
        $('.donation-amount-btn').on('click', function(e) {
            e.preventDefault();
            var amount = $(this).data('amount');
            $('#donation-amount').val(amount);
            $('.donation-amount-btn').removeClass('active');
            $(this).addClass('active');
        });
    }

    /**
     * Modal dialogs
     */
    function initModals() {
        // Image lightbox
        $('.gallery-image').on('click', function(e) {
            e.preventDefault();
            var imgSrc = $(this).attr('href');
            var imgAlt = $(this).find('img').attr('alt');

            var modal = $('<div class="image-modal">' +
                '<div class="modal-overlay"></div>' +
                '<div class="modal-content">' +
                '<button class="modal-close">&times;</button>' +
                '<img src="' + imgSrc + '" alt="' + imgAlt + '">' +
                '</div>' +
                '</div>');

            $('body').append(modal);

            setTimeout(function() {
                modal.addClass('is-open');
            }, 10);

            modal.find('.modal-close, .modal-overlay').on('click', function() {
                modal.removeClass('is-open');
                setTimeout(function() {
                    modal.remove();
                }, 300);
            });
        });
    }

    /**
     * Bootstrap carousel initialization
     */
    function initCarousels() {
        $('.hero-carousel').carousel({
            interval: 5000,
            pause: 'hover',
            wrap: true
        });

        $('.testimonial-carousel').carousel({
            interval: 8000,
            pause: 'hover'
        });
    }

    /**
     * Scroll effects and animations
     */
    function initScrollEffects() {
        // Fade-in on scroll
        var fadeElements = $('.fade-in-on-scroll');

        function checkFadeElements() {
            var windowHeight = $(window).height();
            var scrollTop = $(window).scrollTop();

            fadeElements.each(function() {
                var elementTop = $(this).offset().top;

                if (scrollTop + windowHeight > elementTop + 100) {
                    $(this).addClass('is-visible');
                }
            });
        }

        $(window).on('scroll', checkFadeElements);
        checkFadeElements(); // Initial check

        // Counter animation
        $('.stat-number').each(function() {
            var $this = $(this);
            var countTo = $this.attr('data-count');

            $({ countNum: 0 }).animate({
                countNum: countTo
            }, {
                duration: 2000,
                easing: 'swing',
                step: function() {
                    $this.text(Math.floor(this.countNum));
                },
                complete: function() {
                    $this.text(this.countNum);
                }
            });
        });
    }

    /**
     * Display success/error messages
     */
    function showMessage(type, message) {
        var alertClass = type === 'success' ? 'alert-success' : 'alert-danger';
        var alert = $('<div class="alert ' + alertClass + ' alert-dismissible" role="alert">' +
            '<button type="button" class="close" data-dismiss="alert">&times;</button>' +
            message +
            '</div>');

        $('.message-container').html(alert);

        setTimeout(function() {
            alert.fadeOut(function() {
                $(this).remove();
            });
        }, 5000);
    }

})(jQuery);
```

## Back-End Implementation

### PHP Form Processing

**Contact Form Handler (contact.php)**
```php
<?php
/**
 * Contact Form Processing
 */

// Only process POST requests
if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    header('HTTP/1.1 405 Method Not Allowed');
    exit('Method Not Allowed');
}

// Configuration
define('RECIPIENT_EMAIL', 'info@4paws4patriots.org');
define('SENDER_EMAIL', 'website@4paws4patriots.org');

// Initialize response
$response = array(
    'success' => false,
    'message' => ''
);

// Sanitize and validate input
$name = filter_input(INPUT_POST, 'name', FILTER_SANITIZE_STRING);
$email = filter_input(INPUT_POST, 'email', FILTER_SANITIZE_EMAIL);
$phone = filter_input(INPUT_POST, 'phone', FILTER_SANITIZE_STRING);
$subject = filter_input(INPUT_POST, 'subject', FILTER_SANITIZE_STRING);
$message = filter_input(INPUT_POST, 'message', FILTER_SANITIZE_STRING);

// Validation errors
$errors = array();

// Validate name
if (empty($name) || strlen($name) < 2) {
    $errors[] = 'Please enter your name';
}

// Validate email
if (empty($email) || !filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $errors[] = 'Please enter a valid email address';
}

// Validate message
if (empty($message) || strlen($message) < 10) {
    $errors[] = 'Please enter a message (at least 10 characters)';
}

// Check for errors
if (!empty($errors)) {
    $response['message'] = implode(', ', $errors);
    header('Content-Type: application/json');
    echo json_encode($response);
    exit;
}

// Prepare email
$emailSubject = '4 Paws 4 Patriots - Contact Form: ' . $subject;
$emailBody = "Name: $name\n";
$emailBody .= "Email: $email\n";
$emailBody .= "Phone: $phone\n\n";
$emailBody .= "Subject: $subject\n\n";
$emailBody .= "Message:\n$message\n";

$headers = array();
$headers[] = "From: $SENDER_EMAIL";
$headers[] = "Reply-To: $email";
$headers[] = "X-Mailer: PHP/" . phpversion();
$headers[] = "MIME-Version: 1.0";
$headers[] = "Content-Type: text/plain; charset=UTF-8";

// Send email
if (mail(RECIPIENT_EMAIL, $emailSubject, $emailBody, implode("\r\n", $headers))) {
    // Log successful submission (optional)
    logSubmission($name, $email, 'contact');

    // Send confirmation email to user
    sendConfirmationEmail($email, $name);

    $response['success'] = true;
    $response['message'] = 'Thank you for your message! We will respond soon.';
} else {
    $response['message'] = 'Failed to send message. Please try again later.';
    error_log('Failed to send contact form email');
}

// Return JSON response
header('Content-Type: application/json');
echo json_encode($response);
exit;

/**
 * Log form submission to database or file
 */
function logSubmission($name, $email, $formType) {
    // Could log to database or file
    $logEntry = date('Y-m-d H:i:s') . " - $formType - $name - $email\n";
    file_put_contents('logs/submissions.log', $logEntry, FILE_APPEND);
}

/**
 * Send confirmation email to user
 */
function sendConfirmationEmail($email, $name) {
    $subject = 'Thank you for contacting 4 Paws 4 Patriots';
    $message = "Dear $name,\n\n";
    $message .= "Thank you for contacting 4 Paws 4 Patriots. ";
    $message .= "We have received your message and will respond as soon as possible.\n\n";
    $message .= "Best regards,\n";
    $message .= "4 Paws 4 Patriots Team";

    $headers = "From: " . SENDER_EMAIL;

    mail($email, $subject, $message, $headers);
}
?>
```

### Security Implementation

**Input Validation and Sanitization**
```php
<?php
// Input sanitization functions
function sanitizeString($input) {
    return filter_var(trim($input), FILTER_SANITIZE_STRING, FILTER_FLAG_NO_ENCODE_QUOTES);
}

function sanitizeEmail($input) {
    return filter_var(trim($input), FILTER_SANITIZE_EMAIL);
}

function sanitizeInt($input) {
    return filter_var($input, FILTER_SANITIZE_NUMBER_INT);
}

// Input validation functions
function validateEmail($email) {
    return filter_var($email, FILTER_VALIDATE_EMAIL) !== false;
}

function validatePhone($phone) {
    return preg_match('/^[\d\s\-\(\)]+$/', $phone);
}

// CSRF Token generation and validation
function generateCSRFToken() {
    if (session_status() === PHP_SESSION_NONE) {
        session_start();
    }
    $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    return $_SESSION['csrf_token'];
}

function validateCSRFToken($token) {
    if (session_status() === PHP_SESSION_NONE) {
        session_start();
    }
    return isset($_SESSION['csrf_token']) && hash_equals($_SESSION['csrf_token'], $token);
}

// XSS Prevention
function escapeOutput($string) {
    return htmlspecialchars($string, ENT_QUOTES, 'UTF-8');
}
?>
```

**SQL Injection Prevention (if using database)**
```php
<?php
// Using PDO with prepared statements
function saveContactSubmission($pdo, $name, $email, $message) {
    $sql = "INSERT INTO contact_submissions (name, email, message, created_at)
            VALUES (:name, :email, :message, NOW())";

    $stmt = $pdo->prepare($sql);
    $stmt->execute([
        ':name' => $name,
        ':email' => $email,
        ':message' => $message
    ]);

    return $pdo->lastInsertId();
}

// Database connection with PDO
function getDatabaseConnection() {
    $host = 'localhost';
    $dbname = '4paws4patriots';
    $username = 'db_user';
    $password = 'secure_password';

    try {
        $pdo = new PDO(
            "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
            $username,
            $password,
            [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES => false
            ]
        );
        return $pdo;
    } catch (PDOException $e) {
        error_log('Database connection failed: ' . $e->getMessage());
        return null;
    }
}
?>
```

## Database Design

### Schema (if database implemented)

**Tables**
```sql
-- Contact submissions
CREATE TABLE contact_submissions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    subject VARCHAR(255),
    message TEXT NOT NULL,
    ip_address VARCHAR(45),
    user_agent VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Volunteer applications
CREATE TABLE volunteer_applications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50) NOT NULL,
    address VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(50),
    zip VARCHAR(20),
    interests TEXT,
    availability TEXT,
    experience TEXT,
    background_check_consent BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('pending', 'approved', 'declined') DEFAULT 'pending',
    INDEX idx_email (email),
    INDEX idx_status (status),
    INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Newsletter subscribers
CREATE TABLE newsletter_subscribers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(255),
    subscribed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    unsubscribed_at TIMESTAMP NULL,
    status ENUM('active', 'unsubscribed', 'bounced') DEFAULT 'active',
    confirmation_token VARCHAR(64),
    confirmed BOOLEAN DEFAULT FALSE,
    INDEX idx_email (email),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Donation tracking (basic)
CREATE TABLE donations (
    id INT AUTO_INCREMENT PRIMARY KEY,
    donor_name VARCHAR(255),
    donor_email VARCHAR(255) NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    recurring BOOLEAN DEFAULT FALSE,
    payment_method VARCHAR(50),
    transaction_id VARCHAR(255) UNIQUE,
    status ENUM('pending', 'completed', 'failed', 'refunded') DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP NULL,
    INDEX idx_email (donor_email),
    INDEX idx_transaction (transaction_id),
    INDEX idx_status (status),
    INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## API Integration

### Payment Gateway Integration

**Stripe Integration Example (2016)**
```javascript
// Stripe.js integration (client-side)
var stripe = Stripe('pk_test_YOUR_PUBLISHABLE_KEY');
var elements = stripe.elements();

// Create card element
var card = elements.create('card', {
    style: {
        base: {
            fontSize: '16px',
            color: '#32325d',
        }
    }
});

card.mount('#card-element');

// Handle form submission
var form = document.getElementById('payment-form');
form.addEventListener('submit', function(event) {
    event.preventDefault();

    stripe.createToken(card).then(function(result) {
        if (result.error) {
            // Display error
            var errorElement = document.getElementById('card-errors');
            errorElement.textContent = result.error.message;
        } else {
            // Send token to server
            stripeTokenHandler(result.token);
        }
    });
});

function stripeTokenHandler(token) {
    var form = document.getElementById('payment-form');
    var hiddenInput = document.createElement('input');
    hiddenInput.setAttribute('type', 'hidden');
    hiddenInput.setAttribute('name', 'stripeToken');
    hiddenInput.setAttribute('value', token.id);
    form.appendChild(hiddenInput);

    // Submit form
    form.submit();
}
```

**Server-Side Processing**
```php
<?php
// Stripe PHP SDK
require_once('vendor/autoload.php');

\Stripe\Stripe::setApiKey('sk_test_YOUR_SECRET_KEY');

try {
    $charge = \Stripe\Charge::create([
        'amount' => $_POST['amount'] * 100, // Amount in cents
        'currency' => 'usd',
        'source' => $_POST['stripeToken'],
        'description' => 'Donation to 4 Paws 4 Patriots',
        'receipt_email' => $_POST['email'],
        'metadata' => [
            'donor_name' => $_POST['name'],
            'recurring' => $_POST['recurring'] ?? 'false'
        ]
    ]);

    // Log successful donation
    logDonation($charge);

    // Send thank you email
    sendThankYouEmail($_POST['email'], $_POST['amount']);

    echo json_encode([
        'success' => true,
        'message' => 'Thank you for your donation!'
    ]);

} catch (\Stripe\Exception\CardException $e) {
    echo json_encode([
        'success' => false,
        'message' => 'Payment failed: ' . $e->getMessage()
    ]);
}
?>
```

### Email Service Integration

**MailChimp API Integration**
```php
<?php
/**
 * Subscribe user to MailChimp list
 */
function subscribeToMailChimp($email, $firstName, $lastName) {
    $apiKey = 'your-mailchimp-api-key';
    $listId = 'your-list-id';
    $dataCenter = substr($apiKey, strpos($apiKey, '-') + 1);

    $url = "https://$dataCenter.api.mailchimp.com/3.0/lists/$listId/members/";

    $data = array(
        'email_address' => $email,
        'status' => 'subscribed',
        'merge_fields' => array(
            'FNAME' => $firstName,
            'LNAME' => $lastName
        )
    );

    $ch = curl_init();
    curl_setopt($ch, CURLOPT_URL, $url);
    curl_setopt($ch, CURLOPT_HTTPHEADER, array(
        'Authorization: apikey ' . $apiKey,
        'Content-Type: application/json'
    ));
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($data));
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

    $result = curl_exec($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);

    return $httpCode === 200;
}
?>
```

## Security Implementation

### SSL/HTTPS Configuration

**.htaccess Configuration**
```apache
# Force HTTPS
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# Security headers
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-Content-Type-Options "nosniff"
Header always set X-XSS-Protection "1; mode=block"
Header always set Referrer-Policy "strict-origin-when-cross-origin"

# Hide server information
ServerSignature Off
```

### Form Security

**CAPTCHA Implementation**
```html
<!-- Google reCAPTCHA v2 -->
<form id="contact-form">
    <!-- Form fields -->

    <div class="g-recaptcha" data-sitekey="your-site-key"></div>

    <button type="submit">Send Message</button>
</form>

<script src="https://www.google.com/recaptcha/api.js" async defer></script>
```

```php
<?php
// Verify reCAPTCHA
function verifyCaptcha($response) {
    $secretKey = 'your-secret-key';
    $verifyURL = 'https://www.google.com/recaptcha/api/siteverify';

    $data = array(
        'secret' => $secretKey,
        'response' => $response,
        'remoteip' => $_SERVER['REMOTE_ADDR']
    );

    $options = array(
        'http' => array(
            'header' => "Content-type: application/x-www-form-urlencoded\r\n",
            'method' => 'POST',
            'content' => http_build_query($data)
        )
    );

    $context = stream_context_create($options);
    $result = file_get_contents($verifyURL, false, $context);
    $resultJson = json_decode($result);

    return $resultJson->success;
}
?>
```

## Performance Optimization

### Asset Optimization

**Image Optimization**
```bash
# ImageMagick optimization
convert original.jpg -strip -quality 85 -resize 1920x1080 optimized.jpg

# Create WebP versions with fallback
convert original.jpg -quality 85 optimized.webp
```

**CSS Minification**
```bash
# Using clean-css CLI
cleancss -o main.min.css main.css

# Or in Gulp
gulp.task('css', function() {
    return gulp.src('css/main.css')
        .pipe(cleanCSS())
        .pipe(rename({suffix: '.min'}))
        .pipe(gulp.dest('css/'));
});
```

**JavaScript Minification**
```bash
# Using UglifyJS
uglifyjs main.js -o main.min.js -c -m

# Or in Gulp
gulp.task('js', function() {
    return gulp.src('js/main.js')
        .pipe(uglify())
        .pipe(rename({suffix: '.min'}))
        .pipe(gulp.dest('js/'));
});
```

### Caching Strategy

**.htaccess Caching**
```apache
# Enable compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript application/json
</IfModule>

# Browser caching
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
    ExpiresByType image/gif "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/webp "access plus 1 year"
    ExpiresByType text/css "access plus 1 month"
    ExpiresByType application/javascript "access plus 1 month"
    ExpiresByType application/pdf "access plus 1 month"
    ExpiresByType text/x-javascript "access plus 1 month"
    ExpiresByType image/x-icon "access plus 1 year"
</IfModule>

# Cache-Control headers
<IfModule mod_headers.c>
    <FilesMatch "\.(jpg|jpeg|png|gif|webp|svg)$">
        Header set Cache-Control "max-age=31536000, public"
    </FilesMatch>
    <FilesMatch "\.(css|js)$">
        Header set Cache-Control "max-age=2592000, public"
    </FilesMatch>
</IfModule>
```

## Hosting & Infrastructure

### Recommended Hosting Specifications (2016)

**Shared Hosting Requirements**
- PHP 5.6 or higher
- MySQL 5.6 or higher
- Apache 2.4 with mod_rewrite
- SSL certificate included
- At least 1GB disk space
- Unlimited bandwidth
- cPanel or Plesk control panel
- Email accounts
- Daily backups

**Suitable Hosting Providers (2016)**
- Bluehost
- SiteGround
- HostGator
- DreamHost
- InMotion Hosting

**Domain & DNS**
- Domain registration
- DNS management
- Email forwarding
- WHOIS privacy

## Third-Party Services

### Analytics & Tracking

**Google Analytics**
```html
<!-- Google Analytics -->
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-XXXXXXXX-X', 'auto');
  ga('send', 'pageview');

  // Event tracking for donations
  $('#donation-form').on('submit', function() {
      ga('send', 'event', 'Donation', 'Submit', 'Donation Form');
  });

  // Event tracking for volunteer applications
  $('#volunteer-form').on('submit', function() {
      ga('send', 'event', 'Volunteer', 'Apply', 'Volunteer Application');
  });
</script>
```

### Social Media Integration

**Facebook SDK**
```html
<!-- Facebook Pixel -->
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

## Technical Challenges & Solutions

### Challenge 1: IE 11 Compatibility

**Problem:**
- Modern CSS features not supported
- JavaScript ES6 features not available
- Flexbox needs vendor prefixes

**Solution:**
```html
<!-- Polyfills for IE 11 -->
<!--[if lt IE 9]>
    <script src="js/vendor/html5shiv.min.js"></script>
    <script src="js/vendor/respond.min.js"></script>
<![endif]-->

<script>
    // ES6 polyfills for IE 11
    if (!String.prototype.includes) {
        String.prototype.includes = function(search, start) {
            'use strict';
            if (typeof start !== 'number') {
                start = 0;
            }
            if (start + search.length > this.length) {
                return false;
            } else {
                return this.indexOf(search, start) !== -1;
            }
        };
    }
</script>
```

### Challenge 2: Mobile Performance

**Problem:**
- Large hero images slow on mobile
- Too many HTTP requests
- Slow 3G connections

**Solution:**
```html
<!-- Responsive images with srcset -->
<img srcset="hero-320.jpg 320w,
             hero-640.jpg 640w,
             hero-1024.jpg 1024w,
             hero-1920.jpg 1920w"
     sizes="(max-width: 320px) 280px,
            (max-width: 640px) 600px,
            (max-width: 1024px) 980px,
            1920px"
     src="hero-1024.jpg"
     alt="Veteran with service dog">

<!-- Lazy loading images -->
<img data-src="image.jpg" class="lazyload" alt="Description">

<script>
    // Simple lazy load implementation
    var lazyImages = document.querySelectorAll('.lazyload');
    var imageObserver = new IntersectionObserver(function(entries, observer) {
        entries.forEach(function(entry) {
            if (entry.isIntersecting) {
                var img = entry.target;
                img.src = img.dataset.src;
                img.classList.remove('lazyload');
                imageObserver.unobserve(img);
            }
        });
    });

    lazyImages.forEach(function(img) {
        imageObserver.observe(img);
    });
</script>
```

### Challenge 3: Form Spam

**Problem:**
- Contact forms receiving spam
- Fake volunteer applications
- Bot submissions

**Solution:**
```php
<?php
// Honeypot field (hidden from users, filled by bots)
if (!empty($_POST['website'])) {
    // This is likely spam
    exit('Spam detected');
}

// Time-based protection
if (isset($_POST['timestamp'])) {
    $timeDiff = time() - intval($_POST['timestamp']);
    if ($timeDiff < 3) {
        // Submitted too fast, likely a bot
        exit('Please slow down');
    }
}

// Rate limiting by IP
$ip = $_SERVER['REMOTE_ADDR'];
$submissionsFile = 'data/submissions.json';
$submissions = json_decode(file_get_contents($submissionsFile), true);

if (isset($submissions[$ip])) {
    $lastSubmission = $submissions[$ip];
    if (time() - $lastSubmission < 60) {
        // Too many submissions from this IP
        exit('Please wait before submitting again');
    }
}

// Update submissions log
$submissions[$ip] = time();
file_put_contents($submissionsFile, json_encode($submissions));
?>
```

## Conclusion

The technical implementation of the 4 Paws 4 Patriots website redesign balanced modern web standards with 2016 best practices, browser compatibility requirements, and nonprofit budget constraints. The result is a robust, secure, accessible, and performant website that effectively serves its mission of connecting veterans with service dogs.

**Key Technical Achievements:**
- Fully responsive mobile-first design
- WCAG 2.0 Level AA accessibility compliance
- Cross-browser compatibility including IE 11
- Secure form processing with spam protection
- Payment gateway integration for donations
- Performance-optimized assets and caching
- SEO-friendly architecture
- Analytics and tracking implementation

This technical foundation ensures the website can effectively serve veterans, donors, and volunteers while maintaining high standards of quality, security, and performance.

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

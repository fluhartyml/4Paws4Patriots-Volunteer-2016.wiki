# Development

This page documents the development workflow, methodologies, best practices, and processes used in the 4 Paws 4 Patriots Volunteer Website Redesign project.

## Table of Contents

- [Development Workflow](#development-workflow)
- [Version Control](#version-control)
- [Coding Standards](#coding-standards)
- [Development Environment](#development-environment)
- [Testing Strategy](#testing-strategy)
- [Deployment Process](#deployment-process)
- [Collaboration & Communication](#collaboration--communication)
- [Quality Assurance](#quality-assurance)
- [Documentation Practices](#documentation-practices)
- [Performance Optimization](#performance-optimization)
- [Troubleshooting & Debugging](#troubleshooting--debugging)

## Development Workflow

### Agile-Inspired Approach

While this was a volunteer project without formal agile ceremonies, development followed agile-inspired principles:

**Iterative Development**
- Regular incremental progress
- Continuous feedback incorporation
- Feature-by-feature delivery
- Rapid prototyping
- User-centered iteration

**Phases**
1. **Discovery** (1-2 weeks)
   - Stakeholder interviews
   - Requirements gathering
   - Competitive analysis
   - User research
   - Content inventory

2. **Planning** (1 week)
   - Technical architecture decisions
   - Technology stack selection
   - Timeline estimation
   - Resource allocation
   - Risk assessment

3. **Design** (2-3 weeks)
   - Wireframing
   - Visual design mockups
   - Design system creation
   - Component library
   - Prototype development

4. **Development** (4-6 weeks)
   - Front-end development
   - Back-end development
   - Feature implementation
   - Integration work
   - Continuous testing

5. **Testing** (1-2 weeks)
   - Cross-browser testing
   - Accessibility testing
   - User acceptance testing
   - Performance testing
   - Bug fixing

6. **Launch** (1 week)
   - Pre-launch checklist
   - Deployment
   - Monitoring
   - Post-launch fixes
   - Documentation finalization

7. **Handoff** (1 week)
   - Training materials
   - Documentation delivery
   - Knowledge transfer
   - Support planning

### Feature Development Process

**Standard Workflow**
```
1. Define Feature
   ↓
2. Design Interface
   ↓
3. Create HTML Structure
   ↓
4. Add CSS Styling
   ↓
5. Implement JavaScript Functionality
   ↓
6. Test Across Browsers
   ↓
7. Accessibility Check
   ↓
8. Code Review
   ↓
9. Commit to Repository
   ↓
10. Deploy to Staging
```

**Example: Donation Form Development**
1. Requirements: Payment gateway, multiple amounts, recurring option
2. Wireframe: Form layout and flow
3. HTML: Semantic form structure with validation
4. CSS: Styling with Bootstrap, custom enhancements
5. JavaScript: Form validation, payment processing integration
6. Testing: Cross-browser, different payment methods, error scenarios
7. Accessibility: Labels, ARIA, keyboard navigation
8. Review: Code quality, security check
9. Commit: Version control with descriptive message
10. Deploy: Staging environment testing

## Version Control

### Git Workflow

**Branching Strategy**
```
main (production)
  ├── develop (integration branch)
  │   ├── feature/donation-system
  │   ├── feature/volunteer-portal
  │   ├── feature/veteran-application
  │   └── bugfix/form-validation
```

**Branch Types**
- `main` - Production-ready code
- `develop` - Integration branch for features
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Urgent production fixes
- `release/*` - Release preparation

### Commit Best Practices

**Commit Message Convention**
```
Type: Brief description (50 chars max)

Detailed explanation of what changed and why (72 chars per line)

- Bullet points for multiple changes
- Reference issue numbers if applicable
- Include breaking changes warnings
```

**Types**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Formatting, no code change
- `refactor:` Code refactoring
- `test:` Adding tests
- `chore:` Maintenance tasks

**Examples**
```bash
# Good commit messages
git commit -m "feat: Add recurring donation option to form"
git commit -m "fix: Resolve form validation on Safari mobile"
git commit -m "docs: Update volunteer application instructions"
git commit -m "style: Format CSS to match style guide"
git commit -m "refactor: Simplify donation processing logic"

# Poor commit messages (avoid)
git commit -m "updates"
git commit -m "fix stuff"
git commit -m "WIP"
```

### Repository Structure

```
4Paws4Patriots-Volunteer-2016/
├── .git/                   # Git repository data
├── .gitignore              # Ignored files
├── README.md               # Project documentation
├── LICENSE                 # GPL v3 License
├── index.html              # Homepage
├── about.html
├── programs.html
├── veterans.html
├── donate.html
├── volunteer.html
├── contact.html
├── css/
│   ├── normalize.css
│   ├── bootstrap.css
│   ├── bootstrap.min.css
│   ├── main.css
│   ├── responsive.css
│   └── print.css
├── js/
│   ├── vendor/
│   │   ├── jquery.min.js
│   │   ├── bootstrap.js
│   │   └── modernizr.js
│   ├── plugins/
│   │   ├── jquery.validate.js
│   │   └── lightbox.js
│   └── main.js
├── images/
│   ├── hero/
│   ├── veterans/
│   ├── dogs/
│   ├── logos/
│   └── icons/
├── fonts/
│   ├── OpenSans/
│   └── icons/
├── includes/
│   ├── header.php
│   ├── footer.php
│   ├── navigation.php
│   └── meta.php
├── forms/
│   ├── contact.php
│   ├── volunteer.php
│   ├── veteran-application.php
│   └── donation.php
├── assets/
│   ├── documents/
│   └── downloads/
├── tests/
│   └── accessibility/
└── docs/
    ├── design/
    ├── wireframes/
    └── content/
```

## Coding Standards

### HTML Standards

**Semantic HTML5**
```html
<!-- Good: Semantic structure -->
<header>
  <nav aria-label="Main navigation">
    <ul>
      <li><a href="/">Home</a></li>
    </ul>
  </nav>
</header>

<main>
  <article>
    <h1>Page Title</h1>
    <section>
      <h2>Section Heading</h2>
      <p>Content...</p>
    </section>
  </article>
</main>

<footer>
  <p>&copy; 2016 4 Paws 4 Patriots</p>
</footer>

<!-- Bad: Non-semantic divs -->
<div class="header">
  <div class="nav">
    ...
  </div>
</div>
```

**Best Practices**
- Use semantic HTML5 elements
- Proper heading hierarchy (h1-h6)
- Accessible forms with labels
- ARIA attributes where needed
- Valid HTML5 markup
- Meaningful alt text for images
- Descriptive link text

**Validation**
- W3C HTML Validator
- Regular validation checks
- Fix all errors before commit
- Address warnings when appropriate

### CSS Standards

**Organization**
```css
/* 1. Reset/Normalize */
/* 2. Variables and Mixins (if using preprocessor) */
/* 3. Base styles (html, body, typography) */
/* 4. Layout (header, nav, main, footer) */
/* 5. Components (buttons, forms, cards) */
/* 6. Pages (home, about, etc.) */
/* 7. Utilities (helpers, overrides) */
/* 8. Media queries */
```

**Naming Convention (BEM-inspired)**
```css
/* Block */
.donation-form { }

/* Element */
.donation-form__input { }
.donation-form__button { }

/* Modifier */
.donation-form--recurring { }
.donation-form__button--large { }
```

**Best Practices**
- Mobile-first media queries
- Avoid !important (except utilities)
- Use rem/em for scalability
- Consistent spacing units
- Logical property grouping
- Vendor prefixes for compatibility
- Comment complex sections

**Example**
```css
/* Donation Form Component */
.donation-form {
  max-width: 600px;
  margin: 2rem auto;
  padding: 2rem;
  background: #ffffff;
  border-radius: 4px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.donation-form__heading {
  margin-bottom: 1.5rem;
  font-size: 2rem;
  font-weight: 700;
  color: #003366;
}

.donation-form__input {
  width: 100%;
  padding: 0.75rem;
  margin-bottom: 1rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

.donation-form__button {
  width: 100%;
  padding: 1rem;
  background: #CC0000;
  color: #ffffff;
  border: none;
  border-radius: 4px;
  font-size: 1.125rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.donation-form__button:hover {
  background: #990000;
}

/* Responsive */
@media (min-width: 768px) {
  .donation-form {
    padding: 3rem;
  }

  .donation-form__heading {
    font-size: 2.5rem;
  }
}
```

### JavaScript Standards

**Code Style**
```javascript
// Use strict mode
'use strict';

// Variable declarations
var userName = 'John Doe';  // var in 2016, let/const in ES6
var userAge = 25;
var isActive = true;

// Functions
function calculateDonation(amount, recurring) {
  if (recurring) {
    return amount * 12;
  }
  return amount;
}

// jQuery document ready
$(document).ready(function() {

  // Form validation
  $('#donation-form').validate({
    rules: {
      amount: {
        required: true,
        number: true,
        min: 5
      },
      email: {
        required: true,
        email: true
      }
    },
    messages: {
      amount: 'Please enter a donation amount of at least $5',
      email: 'Please enter a valid email address'
    }
  });

  // Event handlers
  $('.donation-amount').on('click', function() {
    var amount = $(this).data('amount');
    $('#amount-input').val(amount);
  });

});
```

**Best Practices**
- Use strict mode
- Meaningful variable names
- Comment complex logic
- Avoid global variables
- Use jQuery for DOM manipulation (2016)
- Progressive enhancement
- Feature detection (not browser detection)
- Error handling
- Event delegation for dynamic content

### PHP Standards

**Code Style**
```php
<?php
// Contact form processing
if ($_SERVER['REQUEST_METHOD'] === 'POST') {

    // Sanitize input
    $name = filter_var($_POST['name'], FILTER_SANITIZE_STRING);
    $email = filter_var($_POST['email'], FILTER_SANITIZE_EMAIL);
    $message = filter_var($_POST['message'], FILTER_SANITIZE_STRING);

    // Validate
    $errors = array();

    if (empty($name)) {
        $errors[] = 'Name is required';
    }

    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        $errors[] = 'Valid email is required';
    }

    if (empty($message)) {
        $errors[] = 'Message is required';
    }

    // Process if no errors
    if (empty($errors)) {
        // Send email
        $to = 'info@4paws4patriots.org';
        $subject = 'Website Contact Form';
        $body = "Name: $name\nEmail: $email\n\nMessage:\n$message";
        $headers = "From: $email\r\n";

        if (mail($to, $subject, $body, $headers)) {
            $success = 'Thank you! Your message has been sent.';
        } else {
            $errors[] = 'Failed to send message. Please try again.';
        }
    }
}
?>
```

**Best Practices**
- Sanitize all input
- Validate on server side
- Use prepared statements (if using database)
- Prevent SQL injection
- Prevent XSS attacks
- Secure file uploads
- Proper error handling
- Session security

## Development Environment

### Local Setup

**Required Software (2016)**
- Text editor (Sublime Text, Atom, VS Code)
- Web browser (Chrome, Firefox)
- Git
- Local server (XAMPP, MAMP, or built-in PHP)
- Image editor (Photoshop, GIMP)

**Optional Tools**
- Task runner (Gulp, Grunt)
- Package manager (npm, Bower)
- CSS preprocessor (Sass)
- Browser sync for live reload

### Browser DevTools

**Chrome DevTools Usage**
- Element inspection
- Console for JavaScript debugging
- Network tab for performance
- Device emulation for responsive testing
- Lighthouse (if available in 2016)

**Firefox Developer Tools**
- Similar capabilities to Chrome
- Responsive Design Mode
- 3D view for layers
- Accessibility inspector

### Development Server

**Options**
```bash
# PHP built-in server
php -S localhost:8000

# Python SimpleHTTPServer
python -m SimpleHTTPServer 8000

# Node.js http-server
npm install -g http-server
http-server -p 8000

# XAMPP/MAMP
# GUI-based configuration
```

## Testing Strategy

### Browser Testing

**Desktop Testing Matrix**
| Browser | Version | Priority |
|---------|---------|----------|
| Chrome | 50+ | High |
| Firefox | 45+ | High |
| Safari | 9+ | Medium |
| IE 11 | 11 | High |
| Edge | 13+ | Medium |

**Mobile Testing**
- iOS Safari (iPhone 5, 6, 6+)
- Chrome Mobile (various Android)
- Android Browser (older devices)

**Testing Tools**
- Browser DevTools device emulation
- BrowserStack for real devices
- Cross-browser screenshot tools
- Local device testing

### Functional Testing

**Manual Testing Checklist**
- [ ] All links work correctly
- [ ] Forms validate properly
- [ ] Forms submit successfully
- [ ] Error messages display correctly
- [ ] Success messages appear
- [ ] Navigation works on all pages
- [ ] Search functionality works
- [ ] Payment processing works
- [ ] Email confirmations send
- [ ] File uploads work
- [ ] Responsive design works
- [ ] Touch interactions work on mobile

**Form Testing**
- Valid input submission
- Invalid input rejection
- Required field validation
- Email format validation
- Phone format validation
- CAPTCHA functionality
- Spam protection
- File upload limits

### Accessibility Testing

**Tools**
- WAVE browser extension
- axe DevTools
- Screen reader testing (JAWS, NVDA, VoiceOver)
- Keyboard navigation testing
- Color contrast checker
- HTML validator

**Checklist**
- [ ] Semantic HTML used
- [ ] All images have alt text
- [ ] Forms have labels
- [ ] Keyboard navigable
- [ ] Focus visible
- [ ] ARIA attributes where needed
- [ ] Sufficient color contrast
- [ ] No keyboard traps
- [ ] Screen reader friendly
- [ ] Headings in logical order

### Performance Testing

**Metrics**
- Page load time
- Time to first byte (TTFB)
- First contentful paint
- Time to interactive
- Page size
- Number of requests

**Tools**
- Chrome DevTools Network tab
- PageSpeed Insights
- GTmetrix
- WebPageTest
- YSlow

**Targets (2016)**
- Page load < 3 seconds on 3G
- Page load < 1 second on broadband
- Page size < 2MB
- Requests < 50 per page

### User Acceptance Testing

**Stakeholder Review**
- Organization leadership review
- Staff usability testing
- Volunteer feedback
- Veteran user testing
- Donor perspective testing

**Feedback Collection**
- Feature functionality
- Design preferences
- Content clarity
- Navigation ease
- Overall satisfaction

## Deployment Process

### Pre-Launch Checklist

**Content**
- [ ] All content proofread
- [ ] Images optimized
- [ ] Videos working
- [ ] Links verified
- [ ] Contact information correct
- [ ] Legal pages complete (privacy, terms)

**Technical**
- [ ] Forms tested
- [ ] Payment processing tested
- [ ] Email sending working
- [ ] Analytics installed
- [ ] SEO meta tags complete
- [ ] Favicon added
- [ ] 404 page created
- [ ] Robots.txt configured
- [ ] Sitemap.xml generated

**Performance**
- [ ] Images compressed
- [ ] CSS minified
- [ ] JavaScript minified
- [ ] Caching configured
- [ ] Gzip enabled
- [ ] CDN setup (if used)

**Security**
- [ ] SSL certificate installed
- [ ] HTTPS enforced
- [ ] Forms protected from spam
- [ ] File uploads secured
- [ ] Passwords not in code
- [ ] Error reporting disabled (production)

**Browser Testing**
- [ ] Chrome tested
- [ ] Firefox tested
- [ ] Safari tested
- [ ] IE 11 tested
- [ ] Edge tested
- [ ] Mobile browsers tested

**Accessibility**
- [ ] WAVE validation passed
- [ ] Keyboard navigation tested
- [ ] Screen reader tested
- [ ] Color contrast verified

### Deployment Steps

**Staging Deployment**
```bash
# 1. Create production build
npm run build  # If using build tools

# 2. Test on staging server
# Upload files to staging environment
# Test thoroughly

# 3. Get stakeholder approval
```

**Production Deployment**
```bash
# 1. Backup current site
# Create full backup before deployment

# 2. Upload files
# Use FTP/SFTP or git deployment

# 3. Verify deployment
# Check all pages load
# Test critical functionality

# 4. Monitor for errors
# Watch server logs
# Check analytics for issues
```

### Post-Launch

**Monitoring**
- Analytics tracking
- Error log monitoring
- User feedback collection
- Form submission tracking
- Donation tracking
- Performance monitoring

**Support**
- Provide documentation
- Train staff on updates
- Create support plan
- Schedule follow-up reviews

## Collaboration & Communication

### Stakeholder Communication

**Regular Updates**
- Weekly progress reports
- Demo sessions
- Feedback collection
- Status updates
- Timeline adjustments

**Documentation**
- Meeting notes
- Decision logs
- Change requests
- Feature specifications
- Technical documentation

### Code Review

**Review Checklist**
- [ ] Code follows standards
- [ ] Functionality works as expected
- [ ] No console errors
- [ ] Accessibility considered
- [ ] Performance optimized
- [ ] Security reviewed
- [ ] Comments added where needed
- [ ] Tests pass

## Quality Assurance

### Code Quality

**Standards Compliance**
- Valid HTML5
- Valid CSS3
- Linted JavaScript
- PSR standards for PHP (if applicable)

**Best Practices**
- DRY (Don't Repeat Yourself)
- KISS (Keep It Simple, Stupid)
- Separation of concerns
- Progressive enhancement
- Graceful degradation

### Continuous Improvement

**Iteration**
- Collect user feedback
- Analyze analytics
- Identify improvements
- Implement enhancements
- Measure impact

## Documentation Practices

### Code Documentation

**Inline Comments**
```javascript
/**
 * Process donation form submission
 * @param {number} amount - Donation amount
 * @param {boolean} recurring - Whether donation is recurring
 * @returns {object} Processing result
 */
function processDonation(amount, recurring) {
  // Implementation
}
```

**CSS Comments**
```css
/* ==========================================================================
   Donation Form Component
   ========================================================================== */

.donation-form {
  /* Component styles */
}
```

### Project Documentation

**Essential Documents**
- README.md - Project overview and setup
- CONTRIBUTING.md - How to contribute
- LICENSE - GPL v3 license
- CHANGELOG.md - Version history
- docs/ - Additional documentation

## Performance Optimization

### Image Optimization

**Techniques**
- Compress images (TinyPNG, ImageOptim)
- Use appropriate formats (JPEG, PNG, SVG)
- Responsive images (srcset)
- Lazy loading
- Sprite sheets for icons
- WebP with fallbacks

### Code Optimization

**CSS**
- Minification
- Combine files
- Remove unused styles
- Optimize selectors
- Use CSS sprites

**JavaScript**
- Minification
- Concatenation
- Async/defer loading
- Remove unused code
- Optimize loops and logic

**HTML**
- Minimize markup
- Remove comments in production
- Optimize critical rendering path

## Troubleshooting & Debugging

### Common Issues

**Forms Not Working**
```
Issue: Form doesn't submit
Debug:
1. Check browser console for errors
2. Verify form action URL
3. Check PHP server is running
4. Review server error logs
5. Test with simple form
```

**Styles Not Loading**
```
Issue: CSS not applying
Debug:
1. Check file paths are correct
2. Verify CSS file is linked in HTML
3. Clear browser cache
4. Check for CSS syntax errors
5. Use DevTools to inspect elements
```

**JavaScript Errors**
```
Issue: Functionality broken
Debug:
1. Open browser console
2. Read error messages
3. Check line numbers
4. Verify jQuery loaded first
5. Check syntax errors
```

### Debugging Tools

**Browser DevTools**
- Console for errors
- Network tab for requests
- Elements tab for HTML/CSS
- Sources tab for JavaScript
- Performance profiling

**Logging**
```javascript
// JavaScript debugging
console.log('Variable value:', myVar);
console.error('Error occurred:', error);
console.table(arrayData);

// PHP debugging
error_log('Debug message: ' . $variable);
var_dump($data);
```

## Conclusion

This development workflow balanced professionalism with the volunteer nature of the project. It maintained high standards while remaining practical and achievable for pro bono work. The result is a well-crafted, maintainable website that serves its mission effectively.

**Key Principles:**
- User-centered design
- Accessibility first
- Performance matters
- Code quality
- Thorough testing
- Clear documentation
- Continuous improvement

These practices ensured the 4 Paws 4 Patriots website redesign delivered lasting value to the organization and the veterans they serve.

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

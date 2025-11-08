# Getting Started

This guide provides setup instructions and prerequisites for understanding and working with the 4 Paws 4 Patriots Volunteer Website project.

## Table of Contents

- [Project Status](#project-status)
- [Prerequisites](#prerequisites)
- [Development Environment Setup](#development-environment-setup)
- [Repository Access](#repository-access)
- [Understanding the Codebase](#understanding-the-codebase)
- [Running Locally](#running-locally)
- [Project Structure](#project-structure)
- [First Steps](#first-steps)
- [Common Tasks](#common-tasks)
- [Troubleshooting](#troubleshooting)

## Project Status

**Important:** This is a **legacy archived project** from 2016. The repository serves as historical documentation and portfolio reference. It represents volunteer work completed for 4 Paws 4 Patriots nonprofit organization.

### Archived Project Notice

- **Creation Date:** 2016
- **Current Status:** Archived
- **Active Development:** No longer active
- **Purpose:** Portfolio documentation and historical reference
- **Maintenance:** Documentation only

## Prerequisites

To understand and work with this project (if recreating or studying), you'll need familiarity with:

### Required Knowledge

1. **HTML5** - Modern semantic markup
2. **CSS3** - Styling, animations, and responsive design
3. **JavaScript** - Client-side interactivity (ES5/ES6)
4. **Responsive Design** - Mobile-first approach
5. **Web Accessibility** - WCAG 2.0 guidelines
6. **Version Control** - Git and GitHub

### Recommended Knowledge

1. **Bootstrap Framework** - Front-end component library (likely v3.x)
2. **jQuery** - JavaScript library for DOM manipulation
3. **PHP** - Server-side scripting (if backend included)
4. **MySQL** - Database management (if database included)
5. **Web Hosting** - Deployment and hosting concepts
6. **Nonprofit Web Best Practices** - Donor engagement, storytelling

### Software Requirements (2016 Technology Stack)

#### Essential Tools

- **Text Editor/IDE:**
  - Sublime Text 3
  - Atom
  - Visual Studio Code
  - Brackets
  - WebStorm

- **Web Browser:**
  - Google Chrome (latest 2016 version)
  - Firefox (latest 2016 version)
  - Safari (for macOS testing)
  - Internet Explorer 11 (for compatibility)
  - Edge (early versions)

- **Version Control:**
  - Git (2.x)
  - GitHub Desktop (optional)

#### Optional Tools

- **Local Server Environment:**
  - XAMPP (for Windows)
  - MAMP (for macOS)
  - WAMP (for Windows)
  - Built-in PHP server (`php -S localhost:8000`)

- **Package Management:**
  - npm (Node Package Manager)
  - Bower (popular in 2016)

- **Task Runners:**
  - Gulp
  - Grunt

- **Testing Tools:**
  - Chrome DevTools
  - Firefox Developer Tools
  - BrowserStack (cross-browser testing)
  - WAVE (accessibility testing)

- **Graphics/Media:**
  - Adobe Photoshop
  - GIMP
  - Sketch (macOS)

## Development Environment Setup

### 1. Install Git

```bash
# Verify Git installation
git --version

# Configure Git (if not already done)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 2. Clone Repository

```bash
# Clone the repository
git clone https://github.com/fluhartyml/4Paws4Patriots-Volunteer-2016.git

# Navigate to project directory
cd 4Paws4Patriots-Volunteer-2016
```

### 3. Set Up Local Environment

#### Option A: Simple Static Files

If the project is purely HTML/CSS/JavaScript:

```bash
# Navigate to project directory
cd 4Paws4Patriots-Volunteer-2016

# Open in browser (macOS)
open index.html

# Open in browser (Linux)
xdg-open index.html

# Open in browser (Windows)
start index.html
```

#### Option B: Local Server

If PHP or server-side processing is required:

```bash
# Using PHP built-in server
php -S localhost:8000

# Then visit: http://localhost:8000
```

#### Option C: Node.js http-server

```bash
# Install http-server globally
npm install -g http-server

# Run server in project directory
http-server -p 8000

# Visit: http://localhost:8000
```

### 4. Install Dependencies

If the project uses package managers:

```bash
# NPM dependencies (if package.json exists)
npm install

# Bower dependencies (if bower.json exists)
bower install
```

## Repository Access

**GitHub Repository:** [https://github.com/fluhartyml/4Paws4Patriots-Volunteer-2016](https://github.com/fluhartyml/4Paws4Patriots-Volunteer-2016)

### Repository Structure

```
4Paws4Patriots-Volunteer-2016/
├── index.html              # Homepage
├── about.html              # About organization
├── programs.html           # Service dog programs
├── veterans.html           # For veterans seeking help
├── donate.html             # Donation page
├── volunteer.html          # Volunteer opportunities
├── contact.html            # Contact form
├── css/
│   ├── main.css           # Primary stylesheet
│   ├── responsive.css     # Responsive design rules
│   └── bootstrap.css      # Bootstrap framework
├── js/
│   ├── main.js            # Primary JavaScript
│   ├── jquery.min.js      # jQuery library
│   └── bootstrap.js       # Bootstrap components
├── images/
│   ├── hero/              # Hero images
│   ├── veterans/          # Veteran testimonials
│   ├── dogs/              # Service dog photos
│   └── logos/             # Branding assets
├── fonts/                 # Custom web fonts
├── includes/              # Reusable components
│   ├── header.php         # Site header
│   ├── footer.php         # Site footer
│   └── navigation.php     # Navigation menu
├── forms/                 # Form processing
│   ├── contact.php        # Contact form handler
│   └── volunteer.php      # Volunteer application
├── README.md              # Project documentation
└── LICENSE                # GPL v3 License
```

## Understanding the Codebase

### Key Components

#### 1. Homepage (index.html)
- Hero section with mission statement
- Featured success stories
- Call-to-action for donations and applications
- Recent news and updates
- Volunteer opportunities

#### 2. About Section
- Organization history and mission
- Team and leadership
- Impact statistics
- Accreditations and partnerships

#### 3. Programs Section
- Service dog training programs
- Application process for veterans
- Program eligibility requirements
- Success stories and testimonials

#### 4. Veterans Portal
- How to apply
- Eligibility assessment
- Application forms
- Resources and support

#### 5. Donation System
- One-time donations
- Monthly giving programs
- Sponsor a veteran program
- Memorial and honor donations
- Corporate partnerships

#### 6. Volunteer Portal
- Volunteer opportunities
- Application forms
- Training resources
- Volunteer testimonials

### Design Principles

1. **Mobile-First Responsive Design**
   - Optimized for smartphones and tablets
   - Breakpoints for various screen sizes
   - Touch-friendly interface elements

2. **Accessibility**
   - WCAG 2.0 Level AA compliance
   - Semantic HTML5 markup
   - ARIA labels for screen readers
   - Keyboard navigation support
   - High contrast ratios

3. **User-Centered Design**
   - Clear navigation structure
   - Prominent calls-to-action
   - Easy-to-read typography
   - Emotional storytelling with images

4. **Performance**
   - Optimized images
   - Minified CSS and JavaScript
   - Efficient code structure
   - Fast page load times

## Running Locally

### Basic Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/fluhartyml/4Paws4Patriots-Volunteer-2016.git
   cd 4Paws4Patriots-Volunteer-2016
   ```

2. **Start local server**
   ```bash
   # Python 3
   python3 -m http.server 8000

   # Python 2
   python -m SimpleHTTPServer 8000

   # PHP
   php -S localhost:8000

   # Node.js
   npx http-server -p 8000
   ```

3. **Open in browser**
   - Navigate to: `http://localhost:8000`

### Testing Across Devices

#### Desktop Testing
- Chrome (primary development browser)
- Firefox
- Safari (macOS)
- Internet Explorer 11
- Edge

#### Mobile Testing
- Chrome DevTools device emulation
- Firefox Responsive Design Mode
- Safari iOS Simulator (macOS)
- BrowserStack for real device testing

#### Responsive Breakpoints
- **Mobile:** 320px - 767px
- **Tablet:** 768px - 1023px
- **Desktop:** 1024px and above
- **Large Desktop:** 1280px and above

## Project Structure

### File Organization

#### HTML Pages
- Semantic HTML5 structure
- Modular includes for header/footer
- Consistent page templates
- Metadata for SEO

#### CSS Architecture
```
css/
├── normalize.css         # CSS reset
├── bootstrap.css         # Framework
├── main.css              # Custom styles
├── responsive.css        # Media queries
└── print.css             # Print styles
```

#### JavaScript Organization
```
js/
├── vendor/               # Third-party libraries
│   ├── jquery.min.js
│   └── bootstrap.min.js
├── plugins/              # jQuery plugins
│   ├── slider.js
│   └── lightbox.js
└── main.js               # Custom scripts
```

#### Assets
```
images/
├── hero/                 # Large hero images
├── thumbnails/           # Thumbnail images
├── icons/                # Icon set
└── backgrounds/          # Background patterns

fonts/
├── OpenSans/             # Primary font
└── icons/                # Icon fonts
```

## First Steps

### For New Developers

1. **Explore the Homepage**
   - Open `index.html` in your browser
   - Examine the layout and structure
   - Test interactive elements
   - Check responsive behavior

2. **Review the Code**
   - Read through HTML structure
   - Examine CSS organization
   - Study JavaScript functionality
   - Understand includes/modules

3. **Test Functionality**
   - Navigate through all pages
   - Test forms (contact, volunteer, donation)
   - Check links and navigation
   - Verify responsive design

4. **Check Accessibility**
   - Use WAVE browser extension
   - Test keyboard navigation
   - Verify screen reader compatibility
   - Check color contrast ratios

### For Portfolio Reviewers

1. **Examine Design Decisions**
   - Layout and visual hierarchy
   - Color scheme and branding
   - Typography choices
   - User experience flow

2. **Review Code Quality**
   - HTML semantics and structure
   - CSS organization and methodology
   - JavaScript implementation
   - Performance optimizations

3. **Assess Nonprofit Focus**
   - Mission alignment
   - Donor engagement features
   - Volunteer recruitment tools
   - Veteran-centric design

## Common Tasks

### Making Changes

```bash
# Create a new branch
git checkout -b feature/your-feature-name

# Make your changes
# Edit files as needed

# Stage changes
git add .

# Commit changes
git commit -m "Description of changes"

# Push to GitHub
git push origin feature/your-feature-name
```

### Testing Changes

1. **Visual Testing**
   - Check all pages in multiple browsers
   - Test responsive breakpoints
   - Verify visual consistency

2. **Functional Testing**
   - Test all interactive elements
   - Verify form submissions
   - Check navigation links
   - Test on multiple devices

3. **Accessibility Testing**
   - Run WAVE evaluation
   - Test keyboard navigation
   - Verify screen reader compatibility
   - Check ARIA attributes

### Updating Content

1. **Text Content**
   - Edit HTML files directly
   - Update meta descriptions for SEO
   - Ensure consistent tone and voice

2. **Images**
   - Optimize images before adding
   - Use descriptive alt text
   - Maintain aspect ratios
   - Compress for web delivery

3. **Styling**
   - Follow existing CSS conventions
   - Use Bootstrap classes where appropriate
   - Add custom styles to `main.css`
   - Update responsive rules in `responsive.css`

## Troubleshooting

### Common Issues

#### Images Not Loading
```
Problem: Images don't appear
Solution: Check file paths are relative and correct
         Verify image files exist in images/ directory
         Check file extensions match (case-sensitive)
```

#### Styles Not Applying
```
Problem: CSS changes not visible
Solution: Clear browser cache (Ctrl+F5 or Cmd+Shift+R)
         Check CSS file is linked in HTML
         Verify CSS syntax is correct
         Check browser developer console for errors
```

#### JavaScript Not Working
```
Problem: Interactive features broken
Solution: Check browser console for errors
         Verify jQuery is loaded before custom scripts
         Check JavaScript syntax
         Ensure DOM is ready before script execution
```

#### Forms Not Submitting
```
Problem: Contact/volunteer forms not working
Solution: Check PHP server is running
         Verify form action paths are correct
         Check PHP error logs
         Ensure proper SMTP configuration
```

#### Responsive Design Issues
```
Problem: Layout breaks on mobile
Solution: Test with browser DevTools device emulation
         Check media query breakpoints
         Verify viewport meta tag is present
         Review Bootstrap grid usage
```

### Getting Help

- **Documentation:** Review this wiki thoroughly
- **Code Comments:** Check inline code documentation
- **Developer:** Contact Michael Fluharty at [michael@fluharty.com](mailto:michael@fluharty.com)
- **GitHub Issues:** Report problems via GitHub (historical reference only)

## Next Steps

After getting set up, explore:

1. **[Features](Features)** - Learn about the website's capabilities
2. **[Technical Details](Technical-Details)** - Deep dive into the technology stack
3. **[Development](Development)** - Understand the development workflow
4. **[Historical Context](Historical-Context)** - Learn about the 2016 web landscape

## Additional Resources

### Learning Resources

- **HTML5:** MDN Web Docs, W3C Specifications
- **CSS3:** CSS-Tricks, MDN CSS Reference
- **JavaScript:** JavaScript.info, Eloquent JavaScript
- **Bootstrap:** Official Bootstrap 3 Documentation
- **jQuery:** jQuery API Documentation
- **Accessibility:** WebAIM, A11Y Project

### 2016 Web Standards

- HTML5 (W3C Recommendation)
- CSS3 (Various modules at different stages)
- ECMAScript 2015 (ES6)
- WCAG 2.0 Level AA
- Responsive Web Design
- Progressive Enhancement

### Tools & References

- **Can I Use:** Browser compatibility tables
- **W3C Validator:** HTML validation
- **CSS Validator:** CSS validation
- **JSHint:** JavaScript code quality
- **PageSpeed Insights:** Performance testing
- **WAVE:** Accessibility evaluation

---

**Welcome to the project! Thank you for your interest in this volunteer work supporting veterans.**

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

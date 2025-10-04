# Overview

This is a web scraping application designed to extract student information from the University of Port Harcourt's admission registration system (ARIS). The scraper automates the process of querying student records by registration number and extracting contact information such as phone numbers and email addresses.

The application uses Selenium WebDriver for browser automation and BeautifulSoup for HTML parsing. It reads registration numbers from a text file, processes them sequentially, and extracts the relevant student data from the university's web portal.

## Recent Changes (October 3, 2025)

- Created automated web scraper script (`scraper.py`)
- Fixed ChromeDriver initialization by installing chromium and chromedriver system packages
- Configured headless Chromium browser with optimized flags for Replit environment
- Identified correct form selectors through HTML inspection:
  - Input field: name="RegNo" (actual field name on the website)
  - Submit button: XPath targeting button with "Submit" text
- Updated data extraction to read values from input fields (name="phone", name="email")
- Implemented multi-URL retry logic with three portal fallbacks
- Successfully scraped all registration numbers and exported to CSV
- Added Python dependencies: selenium, beautifulsoup4, pandas, webdriver-manager

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Core Technology Stack

**Web Scraping Framework**
- Selenium WebDriver with Chrome for browser automation
- BeautifulSoup4 for HTML parsing and data extraction
- Pandas for data structure and CSV export capabilities

**Browser Configuration**
- Headless Chrome mode for server-compatible execution
- Automated ChromeDriver management via webdriver-manager
- Optimized flags for memory and GPU management (--no-sandbox, --disable-dev-shm-usage, --disable-gpu)

## Application Flow

**Input Processing**
- Registration numbers are read from `reg_numbers.txt`, one per line
- Text file format allows for easy batch processing of multiple students

**Web Automation Workflow**
1. Navigate to the ARIS admission registration portal
2. Locate and populate the registration number input field
3. Submit the form programmatically
4. Wait for page response (3-second delay for dynamic content loading)
5. Extract page source for parsing
6. If data is not found, retry with alternative URLs (onlinepayment, admissionacceptance)
7. Return first successful result or "Not Found" if all URLs fail

**Data Extraction Strategy**
- Uses BeautifulSoup to parse rendered HTML
- Extracts contact data directly from input field values (name="phone", name="email")
- AJAX response populates these input fields dynamically after form submission
- Handles missing data with "Not Found" default values

## Design Decisions

**Headless Browser Approach**
- **Rationale**: The target website likely requires JavaScript execution and session management, making simple HTTP requests insufficient
- **Benefits**: Handles dynamic content, JavaScript-rendered elements, and form submissions
- **Trade-offs**: Higher resource consumption compared to requests-based scraping

**Wait Strategy**
- Uses explicit waits (WebDriverWait) for reliable element detection
- Fixed delays (time.sleep) for page rendering
- **Consideration**: Could be optimized with dynamic wait conditions instead of fixed sleeps

**Chrome-Specific Implementation**
- Targets Chrome/Chromium exclusively
- Uses webdriver-manager for automatic driver version management
- **Alternative considered**: Multi-browser support (Firefox, Edge) was likely deemed unnecessary for this use case

# External Dependencies

## Third-Party Libraries

**Selenium (selenium)**
- Purpose: Browser automation and web interaction
- Used for: Form submission, navigation, and page rendering

**BeautifulSoup4 (bs4)**
- Purpose: HTML parsing and data extraction
- Used for: Extracting structured data from rendered pages

**Pandas (pandas)**
- Purpose: Data manipulation and export
- Used for: Structuring scraped data and CSV generation

**WebDriver Manager (webdriver-manager)**
- Purpose: Automatic ChromeDriver version management
- Used for: Eliminating manual driver installation and updates

## External Services

**University of Port Harcourt ARIS Portal**
- URL: https://aris.uniport.edu.ng/admissionregistration
- Integration: Web scraping via automated form submission
- Data accessed: Student contact information (phone numbers, email addresses)
- Authentication: None apparent (public admission lookup)

## System Requirements

**Chrome/Chromium Browser**
- Required for Selenium WebDriver execution
- Managed automatically via ChromeDriverManager

**Note**: The application currently lacks robust error handling for network failures, rate limiting, or CAPTCHA challenges. Future enhancements should consider retry mechanisms and anti-bot detection workarounds.
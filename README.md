TASK 1 – Web Scraping
Project
Collect a custom book dataset from Books to Scrape, a practice website designed for learning web scraping.
Tools used
- Python
- Requests – downloads webpage HTML
- BeautifulSoup – parses HTML and selects elements
- CSV – stores the collected dataset
Dataset columns
1. title – book title
2. price_gbp – book price in pounds
3. rating – rating converted to a number from 1 to 5
4. availability – stock information shown on the page
5. category – book category from its detail page
6. product_url – link to the book's detail page
How to run (Windows)
1. Install Python.
2. Open PowerShell in this folder.
3. Install packages:
   py -m pip install requests beautifulsoup4
4. Run:
   py web_scraper.py
5. The program creates books_dataset.csv in the same folder.
How the project works
1. Requests downloads the catalogue page.
2. BeautifulSoup parses the HTML.
3. CSS selectors locate each book card.
4. The scraper extracts title, price, rating and availability.
5. It opens each book's detail page to collect its category.
6. It follows the Next link to move through catalogue pages.
7. It saves all collected records in a CSV dataset.
HTML selectors used
- article.product_pod – one book card
- h3 a – book title and product link
- p.price_color – book price
- p.star-rating – book rating
- p.instock.availability – availability
- li.next a – next catalogue page
- ul.breadcrumb li a – category on the detail page
Responsible scraping
This is a practice website. For any other website, check its terms of use and robots.txt first. Respect rate limits, avoid private or login-protected data, and prefer an official API when available.
Conclusion
This project demonstrates HTML inspection, data extraction, link navigation, pagination, error handling and custom dataset creation. Run the script to generate the CSV from the live practice website.

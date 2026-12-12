```python
"""
TASK 1: WEB SCRAPING
Project: Bookstore Dataset Collection
"""

import csv
import re
import time
from pathlib import Path
from urllib.parse import urljoin

import requests
from bs4 import BeautifulSoup

START_URL = "https://books.toscrape.com/"
OUTPUT_FILE = Path(__file__).parent / "books_dataset.csv"

RATING_MAP = {
    "One": 1,
    "Two": 2,
    "Three": 3,
    "Four": 4,
    "Five": 5
}

HEADERS = {
    "User-Agent": "Mozilla/5.0"
}


def scrape_book_details(session, product_url):

    try:
        response = session.get(product_url, timeout=20)
        response.raise_for_status()

        soup = BeautifulSoup(response.text, "html.parser")

        category_links = soup.select("ul.breadcrumb li a")

        if category_links:
            return category_links[-1].get_text(strip=True)

        return "Unknown"

    except requests.RequestException as error:
        print("Detail page error:", error)
        return "Unknown"


def scrape_books():

    books = []
    next_url = START_URL
    page_number = 0

    with requests.Session() as session:

        session.headers.update(HEADERS)

        while next_url:

            page_number += 1

            print(f"\nScraping page {page_number}...")

            try:
                response = session.get(next_url, timeout=20)
                response.raise_for_status()

            except requests.RequestException as error:
                print("Page error:", error)
                break

            soup = BeautifulSoup(
                response.text, "html.parser"
            )

            book_cards = soup.select("article.product_pod")

            if not book_cards:
                print("No books found on this page.")
                break

            for card in book_cards:

                title_link = card.select_one("h3 a")
                price_tag = card.select_one("p.price_color")
                rating_tag = card.select_one("p.star-rating")
                stock_tag = card.select_one(
                    "p.instock.availability"
                )

                if not title_link or not price_tag or not rating_tag:
                    continue

                title = title_link.get("title", "").strip()

                product_url = urljoin(
                    next_url,
                    title_link.get("href", "")
                )

                price_text = price_tag.get_text(strip=True)

                price_match = re.search(
                    r"\d+(?:\.\d+)?",
                    price_text
                )

                price = (
                    float(price_match.group())
                    if price_match else None
                )

                rating_classes = rating_tag.get("class", [])

                rating = 0

                for word in rating_classes:
                    if word in RATING_MAP:
                        rating = RATING_MAP[word]
                        break

                availability = (
                    stock_tag.get_text(" ", strip=True)
                    if stock_tag else "Unknown"
                )

                category = scrape_book_details(
                    session, product_url
                )

                books.append({
                    "title": title,
                    "price_gbp": price,
                    "rating": rating,
                    "availability": availability,
                    "category": category,
                    "product_url": product_url
                })

                time.sleep(0.2)

            next_link = soup.select_one("li.next a")

            if next_link:
                next_url = urljoin(
                    next_url,
                    next_link.get("href")
                )
            else:
                next_url = None

            time.sleep(0.5)

    return books, page_number


def save_to_csv(books):

    if not books:
        print("\nNo data collected!")
        return

    fieldnames = [
        "title",
        "price_gbp",
        "rating",
        "availability",
        "category",
        "product_url"
    ]

    with open(
        OUTPUT_FILE,
        "w",
        newline="",
        encoding="utf-8-sig"
    ) as file:

        writer = csv.DictWriter(
            file,
            fieldnames=fieldnames
        )

        writer.writeheader()
        writer.writerows(books)

    print("\nDataset saved successfully!")
    print("File location:", OUTPUT_FILE)


if __name__ == "__main__":

    print("WEB SCRAPING PROJECT STARTED")

    data, pages = scrape_books()

    save_to_csv(data)

    print("\n========== PROJECT SUMMARY ==========")
    print("Pages visited:", pages)
    print("Total books collected:", len(data))
    print("=====================================")
```

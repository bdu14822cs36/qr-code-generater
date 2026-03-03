# Django QR Menu Generator

A simple Django web app that generates downloadable QR codes for restaurant menu URLs.

## Features

- Input form for:
  - Restaurant name
  - Menu URL
- Generates a QR code image from the URL
- Saves generated QR code to the `media/` folder
- Displays result page with:
  - Restaurant name
  - QR image preview
  - Download button

## Tech Stack

- Python `3.14.3`
- Django `6.0.2`
- qrcode `8.2`
- Pillow `12.1.1`
- Bootstrap `5.3.8` (CDN)

## Project Structure

```text
djangoprojects2/
├── django_qr/
│   ├── settings.py
│   ├── urls.py
│   ├── views.py
│   └── forms.py
├── templates/
│   ├── generate_qr_code.html
│   └── qr_result.html
├── media/                  # generated QR images
├── manage.py
└── db.sqlite3

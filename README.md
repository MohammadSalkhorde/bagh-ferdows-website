<div align="center">

<img src="./banner.svg" alt="Bagh Ferdows" width="100%">

![Python](https://img.shields.io/badge/Python-1e293b?style=for-the-badge) ![Django](https://img.shields.io/badge/Django-1e293b?style=for-the-badge) ![MySQL](https://img.shields.io/badge/MySQL-1e293b?style=for-the-badge) ![JavaScript](https://img.shields.io/badge/JavaScript-1e293b?style=for-the-badge)

</div>

## Overview

A website for the historical and cultural Bagh Ferdows complex in Tehran: visitors read about the site, share memories and buy visit tickets.

## Features

- Registration and login
- Visit ticket booking and history
- Visitor memories and blog
- Locations, visiting rules and hours
- All content managed from the Django admin

## Quick start

```bash
git clone https://github.com/MohammadSalkhorde/bagh-ferdows-website.git
cd bagh-ferdows-website
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd garden
python manage.py migrate
python manage.py runserver
```

## Configuration

Create a `.env` file:

| Variable | Purpose |
| --- | --- |
| `SECRET_KEY` | Django secret key |
| `DB_USER` | MySQL user |
| `DB_PASSWORD` | MySQL password |
| `EMAIL_HOST_USER` | SMTP user |
| `EMAIL_HOST_PASSWORD` | SMTP app password |

## License

Released under the [MIT License](./LICENSE).

---

<div align="center">

Built by [**Mohammad Salkhorde**](https://github.com/MohammadSalkhorde), Python Backend Developer

[LinkedIn](https://www.linkedin.com/in/mohammad-salkhorde/) | [Email](mailto:m.salkhorde444@gmail.com)

</div>

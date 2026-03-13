<div align="center">

<img src="https://kamal-deploy.org/assets/images/opengraph.png" alt="Kamal" width="500" />

# Kamal Workshops

**Learning Kamal — Deploy web apps anywhere with zero downtime.**

[![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-8.1-CC0000?style=for-the-badge&logo=rubyonrails&logoColor=white)](https://rubyonrails.org/)
[![Kamal](https://img.shields.io/badge/Kamal-2.0-4A90D9?style=for-the-badge&logo=docker&logoColor=white)](https://kamal-deploy.org/)
[![Live](https://img.shields.io/badge/Live-newapp.8301738.xyz-00C853?style=for-the-badge&logo=vercel&logoColor=white)](https://newapp.8301738.xyz)

[Live Demo](https://newapp.8301738.xyz) · [Kamal Docs](https://kamal-deploy.org) · [Kamal GitHub](https://github.com/basecamp/kamal)

</div>

---

## About

This project is a hands-on workshop for learning [Kamal](https://kamal-deploy.org) — the deployment tool from Basecamp that lets you deploy containerized web apps to any server with zero downtime.

Built with **Rails 8**, containerized with **Docker**, and deployed via **Kamal** to a VPS — no PaaS required.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | Ruby on Rails 8.1 |
| **Language** | Ruby 3.4 |
| **Database** | SQLite3 |
| **Server** | Puma + Thruster |
| **Jobs** | Solid Queue |
| **Deploy** | Kamal 2 + Docker |
| **SSL** | Let's Encrypt (auto) |

## Getting Started

### Prerequisites

- Ruby 3.4+
- Docker
- Kamal (`gem install kamal`)

### Local Development

```bash
# Clone the repo
git clone https://github.com/<your-username>/kamal-workshops-new.git
cd kamal-workshops-new

# Install dependencies
bundle install

# Setup database
bin/rails db:setup

# Start the server
bin/dev
```

### Deploy with Kamal

```bash
# First-time setup
kamal setup

# Subsequent deploys
kamal deploy

# Check logs
kamal app logs
```

## Project Structure

```
├── config/
│   └── deploy.yml          # Kamal deployment config
├── .kamal/
│   └── secrets             # Environment secrets
├── Dockerfile              # Multi-stage production build
└── ...                     # Standard Rails 8 app
```

## Deployment

The app is deployed to **[newapp.8301738.xyz](https://newapp.8301738.xyz)** using Kamal with:

- Zero-downtime deploys via rolling restarts
- Automatic SSL via Let's Encrypt
- Docker Hub as the container registry
- Persistent SQLite storage with mounted volumes

## License

This project is open source under the [MIT License](LICENSE).

---

<div align="center">
<sub>Built with Ruby on Rails & deployed with Kamal</sub>
</div>
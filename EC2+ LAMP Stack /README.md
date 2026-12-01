# LAMP Stack Architecture

A study and documentation project on the **LAMP stack**, the open-source software bundle used to build, host, and run dynamic websites and web applications. This repository explains each component, the three-tier architecture, the request-response flow, and the stack's strengths, limitations, and alternatives.

## Table of Contents

- [What is LAMP?](#what-is-lamp)
- [Components](#components)
- [Architecture](#architecture)
- [How a Request Flows](#how-a-request-flows)
- [Advantages](#advantages)
- [Limitations](#limitations)
- [Security Considerations](#security-considerations)
- [Variants and Alternatives](#variants-and-alternatives)
- [Real-World Examples](#real-world-examples)
- [Repository Contents](#repository-contents)
- [License](#license)

## What is LAMP?

LAMP is an acronym for four open-source technologies that work together on a single server to deliver dynamic web content.

## Components

| Layer | Technology | Role |
|-------|-----------|------|
| **L** | Linux | Operating system that forms the base layer of the server environment |
| **A** | Apache | HTTP web server that receives browser requests and serves web files |
| **M** | MySQL | Relational database that stores and retrieves application data (MariaDB and PostgreSQL are common alternatives) |
| **P** | PHP | Server-side scripting language that runs application logic, queries the database, and generates dynamic HTML (Python or Perl can also fill this role) |

## Architecture

LAMP follows a **three-tier architecture**, with Linux hosting all three tiers.

```
        ┌─────────────────────┐
        │   Client (Browser)  │
        └──────────┬──────────┘
                   │  1. HTTP request
                   ▼
┌──────────────────────────────────────────┐
│   LINUX  (operating system layer)        │
│  ┌────────────────────────────────────┐  │
│  │  APACHE  (web tier)                │  │
│  │  - receives request                │  │
│  │  - serves static files (HTML/CSS)  │  │
│  └───────────┬────────────▲───────────┘  │
│              │ 2. pass    │ 5. return    │
│              │ script     │ HTML         │
│              ▼            │              │
│  ┌────────────────────────┴───────────┐  │
│  │  PHP  (application tier)           │  │
│  │  - runs the script                 │  │
│  │  - builds dynamic HTML             │  │
│  └───────────┬────────────▲───────────┘  │
│              │ 3. SQL     │ 4. result    │
│              │ query      │ set          │
│              ▼            │              │
│  ┌────────────────────────┴───────────┐  │
│  │  MySQL  (data tier)                │  │
│  │  - stores / retrieves data         │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
                   │  6. HTTP response (HTML)
                   ▼
        ┌─────────────────────┐
        │   Client (Browser)  │
        └─────────────────────┘
```

- **Web tier (Apache):** handles HTTP and serves static content directly.
- **Application tier (PHP):** executes business logic for dynamic pages.
- **Data tier (MySQL):** persists and returns data.

At scale, the database is often moved to its own server and a load balancer is placed in front of multiple web servers.

## How a Request Flows

1. The user's browser sends an HTTP request to the server.
2. Apache receives the request on Linux and passes dynamic scripts to PHP.
3. PHP executes the code and sends SQL queries to MySQL.
4. MySQL returns the result set to PHP.
5. PHP builds the response (typically HTML) and hands it to Apache.
6. Apache sends the finished page back to the browser.

## Advantages

- Free and open source, with low hosting cost
- Mature, stable, and extensively documented
- Large community and wide hosting support
- Modular: each layer can be swapped (for example MariaDB for MySQL, or Python for PHP)

## Limitations

- Scaling a single database can become a bottleneck
- PHP's synchronous request model can limit high-concurrency workloads
- Apache can be heavier than alternatives such as Nginx under heavy load
- Tightly coupled single-server setups are harder to scale horizontally

## Security Considerations

- Prevent SQL injection with prepared statements and input validation
- Keep Linux, Apache, PHP, and MySQL patched and updated
- Apply strict file permissions and least-privilege database accounts
- Disable unused modules and services, and use HTTPS

## Variants and Alternatives

| Stack | Difference |
|-------|-----------|
| **LEMP** | Nginx instead of Apache |
| **WAMP / MAMP** | Runs on Windows / macOS |
| **MEAN / MERN** | JavaScript across the stack (MongoDB, Express, Angular/React, Node.js) |
| **Cloud-managed** | Managed web, application, and database services |

## Real-World Examples

- WordPress and Drupal
- Many traditional content-driven and e-commerce websites

## Repository Contents

```
.
├── README.md                  # Project documentation
└── lamp-architecture.png      # Architecture diagram (add your exported image here)
```

## License

This project is released under the MIT License. Add a `LICENSE` file to the repository to apply it.

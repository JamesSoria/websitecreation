# websitecreation
Walkthrough of creating a website with claude and hosting 
# Self-Hosted Personal Portfolio Architecture

A comprehensive technical breakdown of my personal portfolio website. This project serves as both a digital resume and a demonstration of full-stack infrastructure management. It showcases the integration of AI-assisted development, local self-hosting on single-board hardware, and edge network optimization to deliver a fast, secure, and modern web experience.

---

## 🎨 1. Design & Development Phase

The frontend was built entirely from scratch to ensure a lightweight footprint and complete control over the UI/UX, avoiding bloated CMS platforms.

* **Visual Architecture via Savee:** Before writing any code, I created a comprehensive mood board using **Savee**. This provided the foundational image references, typography combinations, and minimalist aesthetic frameworks that guided the entire design process.
* **AI-Assisted Engineering via Claude:** The complete web design, responsive CSS layouts, and backend logic scaffolding were generated through iterative prompting with **Claude**. This allowed for rapid prototyping of the frontend, converting the Savee visual references into production-ready HTML and CSS.

---

## 🏠 2. Local Infrastructure & Hardware

Rather than relying on AWS, DigitalOcean, or Vercel, this application is completely self-hosted. This approach maximizes data ownership, eliminates recurring cloud hosting fees, and provides hands-on experience with bare-metal server administration.

* **Hardware Base:** The site runs on a dedicated Raspberry Pi single-board computer. 
* **Operating System:** Headless Raspberry Pi OS (Debian-based Linux), managed entirely via SSH.

---

## 🌐 3. Web Server Configuration (Nginx)

To serve the static assets securely and efficiently, Nginx was deployed as the primary web server.

1. **Installation:** Deployed using the native package manager (`sudo apt update && sudo apt install nginx`).
2. **Security by Design (Port 8080):** Out of the box, the server environment was deliberately configured to listen internally on port `8080`. By avoiding the default HTTP/HTTPS ports (`80` and `443`), the web server is isolated and protected from direct local exposure or automated network scraping.

**Example Configuration (`/etc/nginx/sites-available/portfolio`):**
```nginx

server {
    listen 8080;
    server_name localhost;
    root /var/www/html/portfolio;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}

🛠️ 4. The Edge Routing Challenge: Clean URLs

Once deployed, the core technical hurdle involved URL normalization. For SEO purposes and aesthetic cleanliness, I needed to enforce extensionless URLs (e.g., routing users to `example.com/projects` instead of `example.com/projects.html`).

* **Attempt 1 (Local Nginx Rewrite Loops):** I initially attempted to strip the `.html` extensions purely inside the local Nginx configuration file using standard rewrite rules. However, because the traffic was being proxied through the Cloudflare tunnel, this resulted in persistent internal routing loops that continuously broke the page resolution.
* **Attempt 2 (Edge Regex Restrictions):** I then attempted to handle the rewrites at the Cloudflare edge layer using their advanced `regex_replace` HTTP expression functions. This failed because standard regular expression functions are locked behind Cloudflare's Business/Enterprise licensing tiers.

## 💡 5. The Final Solution: Cloudflare Wildcard Redirects

The routing loop was ultimately solved at the edge network layer by engineering a custom **Cloudflare Single Redirect Rule** that leverages native, free-tier wildcard pattern variables. 

This handles the URL normalization instantly across Cloudflare's global CDN, resolving the issue long before the traffic ever touches the local Raspberry Pi.

### Edge Rule Implementation

| Parameter | Configuration Setting | Purpose |
| :--- | :--- | :--- |
| **Rule Name** | `Strip HTML Extension` | Identifies the rule in the dashboard. |
| **Matching Engine** | Wildcard pattern | Bypasses the need for paid regex functions. |
| **Request URL** | `https://example.com/*.html` | Catches any incoming request ending in `.html`. |
| **Override Type** | Static URL Redirect | Enables direct manipulation of the requested path. |
| **Target URL** | `https://example.com/${1}` | Drops the extension using the captured wildcard variable. |
| **Status Code** | 301 - Permanent Redirect | Informs search engines of the permanent structural change. |

### Architectural Outcome
When a visitor requests a page like `/about.html`, Cloudflare instantly intercepts the request at the nearest geographic edge server. It captures the URI path prior to the `.html` into the `${1}` variable and issues a sub-millisecond 301 redirect to the clean `/about` route. This delivers a highly optimized user experience, flawless SEO structure, and zero unnecessary processing overhead on the self-hosted infrastructure.

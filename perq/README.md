
# Perq — Student Access, Simplified

<p align="center">
  **Discover student discounts. Verify your eligibility. Unlock more for less.**
</p>

Perq is a Chrome extension designed to help college students discover and access exclusive student discounts across popular platforms. It identifies supported websites, presents relevant student offers, and provides verification guidance to make claiming student benefits easier.

## Why Perq?

Students often miss out on valuable discounts because they don't know which platforms offer student benefits or how to complete the verification process.

Perq bridges this gap by bringing student offers and verification guidance closer to the websites students already use.

## Features

- **Automatic Offer Detection:** Identifies supported websites and displays relevant student offers.
- **Direct Claim Links:** Navigate to official student discount and verification portals.
- **Step-by-Step Verification:** Get guidance on verifying student eligibility.
- **Multiple Offer Categories:** Explore discounts across streaming, music, development tools, and lifestyle platforms.
- **Perq Vault:** Manage site preferences and claimed offers.
- **Smart Follow-ups:** Receive follow-up prompts when revisiting websites.
- **Remote Offer Configuration:** Dynamically loads offer information with a local fallback configuration.

## Supported Platforms

| Category                   | Platforms               |
| -------------------------- | ----------------------- |
| Streaming                  | YouTube, Prime Video    |
| Music                      | Spotify, Apple Music    |
| Development & Productivity | GitHub, Notion, Figma   |
| Technology & Lifestyle     | Apple, Samsung, UNiDAYS |

*Offer availability and eligibility requirements are determined by the respective platforms.*

## Tech Stack

- HTML
- CSS
- JavaScript
- Chrome Extension Manifest V3
- Chrome Storage API
- JSON-based configuration

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/roxanette/perq.git
cd perq
```

### Install the Chrome Extension

1. Open Google Chrome.
2. Navigate to `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the project folder.
6. Visit a supported website and explore available student offers.

## Deployment — Vercel

Perq's web interface can be deployed using Vercel.

1. Push the project to your GitHub repository.
2. Visit [Vercel](https://vercel.com/).
3. Sign in using your GitHub account.
4. Select **Add New Project**.
5. Import the `roxanette/perq` repository.
6. Configure the framework preset and build settings according to the web application's structure.
7. Click **Deploy**.

Once deployment is complete, Vercel will provide a public URL for the project.

**Live Demo:** Coming Soon

## Privacy

Perq uses browser storage for local preferences and claim-related states. Refer to the [Privacy Policy](privacy.html) for more information.

## Contributing

Contributions, suggestions, and feedback are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Submit a pull request.

## Author

**Rohini S R**

B.Tech Computer Science and Engineering
REVA University, Bengaluru

[GitHub](https://github.com/roxanette)

---

<p align="center">
  Made to make student life more rewarding.
</p>

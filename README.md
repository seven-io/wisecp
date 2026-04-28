<p align="center">
  <img src="https://www.seven.io/wp-content/uploads/Logo.svg" width="250" alt="seven logo" />
</p>

<h1 align="center">seven SMS for WISECP</h1>

<p align="center">
  Drop-in SMS gateway for <a href="https://www.wisecp.com/">WISECP</a> - covers both notification and international SMS modules.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-teal.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/WISECP-module-blue" alt="WISECP module" />
  <img src="https://img.shields.io/badge/PHP-7.4%2B-purple" alt="PHP 7.4+" />
</p>

---

## Features

- **Notification & International** - Use seven as the *Notification Module*, *International Service Module*, or both
- **Custom Sender ID** - Up to 11 alphanumeric or 16 numeric characters

## Prerequisites

- A [WISECP](https://www.wisecp.com/) installation
- A [seven account](https://www.seven.io/) with API key ([How to get your API key](https://help.seven.io/en/developer/where-do-i-find-my-api-key))

## Installation

1. Download the [latest release](https://github.com/seven-io/wisecp/releases/latest/download/seven-wisecp-latest.zip).
2. Extract it into `/path/to/wisecp/coremio/modules/SMS`.
3. Log in to the WISECP admin and go to **Settings > SMS**.
4. Set **seven** as *Notification Module* or *International Service Module* and click **Save Settings**.
5. Click **seven** in the left tab pane, paste your API key and click **Save Settings**.

WISECP will now route SMS through seven. See the [WISECP SMS docs](https://docs.wisecp.com/en/kb/sms-delivery-service) for details on how SMS is dispatched.

## Configuration

| Setting | Description |
|---------|-------------|
| API Key | Your seven API key. Required for sending. |
| Sender ID | Custom sender displayed on the recipient device. Max 11 alphanumeric or 16 numeric characters. Country-specific restrictions may apply. |

## Support

Need help? Feel free to [contact us](https://www.seven.io/en/company/contact/) or [open an issue](https://github.com/seven-io/wisecp/issues).

## License

[MIT](LICENSE)

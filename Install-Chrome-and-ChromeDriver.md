# Install Chrome and ChromeDriver

## 1. **Install Google Chrome**

- Download and install [Google Chrome](https://www.google.com/chrome/).
- After installation, open `chrome://version/` in Chrome to check your current version.

  **Example:** `130.0.6723.117 (Official Build) (arm64)`

## 2. **Install ChromeDriver**

To ensure compatibility, install the version of ChromeDriver that matches your installed version of Chrome.

You can choose one of the following methods:

### **Method A: Download from Chrome for Developers**

- Visit the [ChromeDriver Downloads](https://developer.chrome.com/docs/chromedriver/downloads) page.
- Locate and download the ChromeDriver version that matches your Chrome version.

### **Method B: Install via npm**

- Ensure [Node.js](https://nodejs.org) and [npm](https://www.npmjs.com) are installed on your system.
- Install ChromeDriver globally using the following command (replace `[version]` with your ChromeDriver version):

  ```bash
  npm install -g chromedriver@[version]
  ```

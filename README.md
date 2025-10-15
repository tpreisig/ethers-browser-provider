# Ethers BrowserProvider Demo
![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-orange)

This project demonstrates the usage of the `ethers.js` library's `BrowserProvider` to interact with an Ethereum wallet (e.g., MetaMask) in a web browser. The application connects to an Ethereum provider, retrieves network and account details, and displays them in a user-friendly interface styled with Tailwind CSS.


## Features

- Connects to an Ethereum wallet using `ethers.BrowserProvider`.
- Retrieves and displays:
  - Provider type
  - Network name
  - Chain ID
  - Account address
  - Account balance (in ETH)
  - Latest block number
- Handles errors gracefully with user feedback.
- Responsive design with Tailwind CSS for styling.

## Prerequisites

- A modern web browser (e.g., Chrome, Firefox).
- An Ethereum wallet browser extension (e.g., [MetaMask](https://metamask.io/)) installed and configured.
- Internet connection to load external dependencies (`ethers.js` and Tailwind CSS via CDN).

## Project Images

![Screenshot](assets/ProviderInfo.png)
![Screenshot](assets/ProviderInfoResponse.png)

## Installation

1. **Clone or Download the Repository**
   - Clone it to your local machine:
  
     ```bash
     git clone https://github.com/tpreisig/ethers-browser-provider.git
     ```

   - Alternatively, save the provided HTML code as `index.html`.

2. **Serve the Application**:
   - You can open `index.html` directly in a browser using a file URL (`file://`), but for full functionality (e.g., MetaMask interaction), serve it via a local web server:

     ```bash
     npx http-server
     ```

   - Alternatively, use any web server (e.g., Python's `http.server`):
  
     ```bash
     python3 -m http.server 8080
     ```

   - Access the application at `http://localhost:8080` (or the appropriate port).

## Usage

1. Open the application in a browser with MetaMask installed.
2. Click the "Provider Info" button to connect to your Ethereum wallet.
3. Approve the connection request in MetaMask.
4. View the provider details displayed on the page, including network information, account address, balance, and the latest block number.
5. If an error occurs (e.g., no wallet detected), an error message will be displayed.

## Code Structure

- **HTML**:
  - The main structure is defined in `index.html`.
  - Uses Tailwind CSS for styling via CDN.
  - Loads `ethers.js` (version 6.15.0) via CDN.
- **JavaScript**:
  - Initializes a `BrowserProvider` using `window.ethereum`.
  - Requests account access and retrieves network details, account address, balance, and block number.
  - Updates the UI dynamically with the retrieved information.
  - Includes error handling to display issues (e.g., missing MetaMask).
- **Styling**:
  - Uses Tailwind CSS for a responsive, modern UI with a gradient background, glassmorphism effects, and hover transitions.

## Dependencies

- **[ethers.js](https://docs.ethers.io/v6/)** (v6.15.0): A JavaScript library for interacting with Ethereum.
- **[Tailwind CSS](https://tailwindcss.com/)**: A utility-first CSS framework for styling the application.

Both are loaded via CDN, so no additional installation is required.

## Error Handling

- If no Ethereum provider (e.g., MetaMask) is detected, an error message is displayed.
- Other potential errors (e.g., user denies wallet connection) are caught and shown in the UI with a red background.

## Debugging

- Open the browser's developer console (F12 or right-click > Inspect > Console) to view detailed logs of provider details and errors.
- Example log output:
  ```
  🛠️ PROVIDER DETAILS: { providerType: "BrowserProvider", networkName: "mainnet", ... }
  🛠️ SIGNER: {...}
  ```

## Limitations

- Requires an Ethereum wallet extension (e.g., MetaMask) to function fully.
- Relies on CDN for `ethers.js` and Tailwind CSS, so an internet connection is needed.
- Only supports browser environments with `window.ethereum` (e.g., MetaMask-compatible wallets).

## License

This project is provided as a demonstration and is not licensed for commercial use. Refer to the licenses of `ethers.js` and Tailwind CSS for their respective terms.
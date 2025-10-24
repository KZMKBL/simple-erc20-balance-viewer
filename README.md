# Simple ERC-20 Balance Viewer

This is a basic, frontend-only application (HTML, CSS, JavaScript, and Ethers.js) created to demonstrate fundamental Web3 interaction skills.

## Goal

* To connect to a user's Web3 wallet (e.g., MetaMask).
* To interact with a predefined ERC-20 smart contract to query and display the user's token balance.
* **This project serves as a showcase of basic blockchain integration capabilities for a potential Web3 developer.**

## How It Works

1.  When the page loads, the Ethers.js library, included via CDN, is ready.
2.  The user clicks the "Connect Wallet" button.
3.  The `connectWallet()` function is called, requesting wallet connection via `window.ethereum`.
4.  Upon successful connection, the `balanceOf()` function of the predefined token contract (`TOKEN_ADDRESS`) is called to query the user's balance.
5.  The result is converted into a human-readable decimal format and displayed on the screen.

## Setup and Running

This project requires no Node.js dependencies; it runs directly in the browser.

1.  Clone or download this repository to your local machine.
2.  Open the `index.html` file in your web browser.
3.  Ensure your wallet is set to the **Ethereum Goerli Test Network** (The token address inside the project is configured for Goerli).
4.  Click the "Connect Wallet" button and approve the connection via your wallet.
5.  Your token balance will be displayed on the screen.

---
**Technologies:** HTML, CSS, Vanilla JS, Ethers.js (CDN)
**Network:** Ethereum Goerli Test Network

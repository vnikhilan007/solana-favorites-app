# Solana Favorites App

An **Anchor-based Solana program** that lets users securely store and manage their favorites list.  
It leverages **Program Derived Accounts (PDAs)** to ensure each user can only update their own data.  
Built with **Rust, Anchor, and TypeScript**, featuring automated tests and localnet support.

---

## 📌 Features
- Rust-based Solana smart contract
- Anchor framework for program development
- TypeScript + Mocha tests
- Secure account ownership checks
- Prettier for code formatting
- Localnet support for learning and experimentation

---
## ⚡ How to Run Locally

```bash
# 1. Install Tools
# Install Anchor → https://book.anchor-lang.com/getting_started/installation.html
# Install Solana CLI → https://docs.solana.com/cli/install-solana-cli-tools
# Ensure Node.js and yarn (or pnpm) are installed

# 2. Install Dependencies
yarn install
# or
pnpm install

# 3. Build, Test, and Run Client
anchor build
anchor test
anchor run client

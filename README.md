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

## 📂 Project Structure
favorites-app/
│── Anchor.toml
│── Cargo.toml
│── package.json
│── tsconfig.json
│── README.md
│── .gitignore
│── .prettierignore
│
├── programs/ # Anchor smart contracts (Rust)
│ └── favorites/
│ ├── src/ # Rust program code
│ └── Cargo.toml
│
├── tests/ # Mocha/TypeScript tests
│ └── favorites.test.ts
│
└── scripts/ # Optional scripts

yaml
Copy
Edit

---

## ⚡ How to Run Locally

### 1. Install Tools
- Install [Anchor](https://book.anchor-lang.com/getting_started/installation.html)  
- Install [Solana CLI](https://docs.solana.com/cli/install-solana-cli-tools)  
- Ensure Node.js and yarn (or pnpm) are installed.

### 2. Install Dependencies
Extract the project files into your directory and run:

```bash
yarn install
(or with pnpm)

bash
Copy
Edit
pnpm install
3. Build the Program
bash
Copy
Edit
anchor build
4. Run Tests
bash
Copy
Edit
anchor test
5. Run Client
bash
Copy
Edit
anchor run client
⚠️ Note: You may need to adjust client and test code for a local Node.js environment.
For example, if using pg.wallets.myWallet, manually load each keypair instead.

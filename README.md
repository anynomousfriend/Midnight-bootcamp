# 🚀 EDDA - Midnight Starter Template
- A starter template for building on Midnight Network with React frontend and smart contract integration.
- **[Live Demo → counter.nebula.builders](https://counter.nebula.builders)**

## 📦 Prerequisites

- [Node.js](https://nodejs.org/) (v23+) & [npm](https://www.npmjs.com/) (v11+)
- [Docker](https://docs.docker.com/get-docker/)
- [Git LFS](https://git-lfs.com/) (for large files)
- [Compact](https://docs.midnight.network/relnotes/compact-tools) (Midnight developer tools)
- [Lace](https://chromewebstore.google.com/detail/hgeekaiplokcnmakghbdfbgnlfheichg?utm_source=item-share-cb) (Browser wallet extension)
- [Faucet](https://faucet.preview.midnight.network/) (Preview Network Faucet)

## Known Issues

- There’s a not-yet-fixed bug in the arm64 Docker image of the proof server.
- Workaround: Use Bricktower proof server. **bricktowers/proof-server:6.1.0-alpha.6**

## 🛠️ Setup

### 1️⃣ Install Git LFS

```bash
# Install and initialize Git LFS
sudo dnf install git-lfs  # For Fedora/RHEL
git lfs install
```

### 2️⃣ Install Compact Tools

```bash
# Install the latest Compact tools
curl --proto '=https' --tlsv1.2 -LsSf \
  https://github.com/midnightntwrk/compact/releases/latest/download/compact-installer.sh | sh
```
```bash
# Install the latest compiler
# Compact compiler version 0.27 should be downloaded manually. Compact tools does not support it currently. 
compact update +0.27.0
```

### 3️⃣ Install Node.js and docker
- [Node.js](https://nodejs.org/) & [npm](https://www.npmjs.com/)
- [Docker](https://docs.docker.com/get-docker/)

### 4️⃣ Verify Installation
```bash
# Check versions
node -v  
npm -v   
docker -v
git lfs version
compact check  # Should show latest version
```

## 📁 Project Structure

```
├── counter-cli/         # CLI tools
├── counter-contract/    # Smart contracts
└── frontend-vite-react/ # React application
```

## 🔗 Setup Instructions

### Install Project Dependencies and compile contracts
  ```bash
   # In one terminal (from project root)
   npm install
   npm run build
   ```

### Setup Env variables

1. **Create .env file from template under counter-cli folder**
   - [`counter-cli/.env_template`](./counter-cli/.env_template)

2. **Create .env file from template under frontend-vite-react folder**
   - [`frontend-vite-react/.env_template`](./frontend-vite-react/.env_template)

### Start Development In Preview Network or
   ```bash   
   # In one terminal (from project root)
   npm run dev:frontend
   ```

### Start Development In Undeployed Network
   ```bash   
   # In one terminal (from project root)
   npm run setup-standalone
   
   # In another terminal (from project root)
   npm run dev:frontend
   ```
---

## ✅ Deployment Proof

The counter contract has been successfully compiled, deployed, and integrated with the frontend.

| Detail | Value |
|---|---|
| **Contract Address** | `c18f5e43972918fe47173f0d90039c4a54500a42415605b30de13b44a6ae7bea` |
| **Wallet Address** | `mn_addr_undeployed1h3ssm5ru2t6eqy4g3she78zlxn96e36ms6pq996aduvmateh9p9sk96u7s` |
| **Network** | Local (undeployed) |
| **Deployed At** | `2026-02-10T11:08:50.871Z` |

### Steps Completed

1. ✅ Installed prerequisites (Node.js, Docker, Git LFS, Compact tools)
2. ✅ Cloned repository and installed dependencies (`npm install && npm run build`)
3. ✅ Started local Midnight network via Docker (node, indexer, proof server)
4. ✅ Deployed counter contract using `npm run deploy` in `counter-cli/`
5. ✅ Configured frontend `.env` with deployed contract address
6. ✅ Copied ZK circuit assets to frontend (`npm run copy-contract-keys`)
7. ✅ Verified frontend dev server connects to the deployed contract

---

<div align="center"><p>Built with ❤️ by <a href="https://eddalabs.io">Edda Labs</a></p></div>

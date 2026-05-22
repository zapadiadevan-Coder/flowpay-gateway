# FlowPay | High-Velocity Global Payments 🚀

FlowPay is a premium, lightweight, single-page fintech application optimized to facilitate instantaneous peer-to-peer domestic and international token settlements with absolute zero user transaction gas friction.

---

## 🌐 Live Deployments
* **Production URL**: https://hackathon-taupe-five-82.vercel.app/
* **Underlying Network**: Base Sepolia Cryptographic Test Network

---

## ⚡ Core Engineering Modules

### 1. Universal Gas Framework (UGF) Meta-Transaction Routing
FlowPay introduces an off-chain typed data signing layer. End-users authorize transaction intentions seamlessly with their private keys, while our secure backend infrastructure proxy intercepts, relays, and pays the blockchain gas processing fees on behalf of the user—achieving a sponsored, completely free $0 gas transfer experience.

### 2. Real-Time Foreign Exchange (FX) Math Localization
Built directly into the core state pipeline is a dynamic timezone and geographical localization sniffing engine. When a client initiates a profile sync, the app handles background asynchronous network fetch requests against live token pricing ledgers to seamlessly compute, format, and render primary USD wallet balances into clean, localized currency variants (INR / €) matching real-world FX data.

### 3. Persistent In-Memory State Cache Pools
To protect data integrity against accidental browser canvas refreshes during evaluation sessions, FlowPay couples standard React lifecycles with robust local memory persistence layer synchronization (localStorage). Balances, user state parameters, and complete multi-network transaction activity logs survive browser reload triggers cleanly.

---

## 👥 Engineering & Project Management Team

* **Devan Zapadia** - *Lead Full-Stack Architect & Core Protocol Engineer*
  * Responsible for the React state pipeline, UGF gasless signature overlay drawers, localStorage cache layers, and real-time multi-currency API conversion logic math.

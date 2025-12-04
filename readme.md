<div align="center">

# 🐰 Directus

### Real-time API and App Dashboard for Managing SQL Database Content

[![License](https://img.shields.io/badge/License-BSL%201.1-blue.svg)](./license)
[![Node](https://img.shields.io/badge/node-22-green.svg)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-74.9%25-blue.svg)](https://www.typescriptlang.org/)
[![Vue](https://img.shields.io/badge/Vue-23.2%25-brightgreen.svg)](https://vuejs.org/)

[Website](https://directus.io) • [Documentation](https://docs.directus.io) • [Discord](https://directus.chat) • [Twitter](https://twitter.com/directus)

</div>

---

## ✨ What is Directus?

Directus is a **real-time API and App dashboard** for managing SQL database content. It's a powerful, flexible, and modern platform that instantly transforms any SQL database into a dynamic API with a beautiful admin interface.

### 🎯 Key Features

- **🚀 REST & GraphQL API** - Instantly layers a blazingly fast Node.js API on top of any SQL database
- **💾 Manage Pure SQL** - Works with new or existing SQL databases, no migration required
- **🗄️ Multi-Database Support** - Supports PostgreSQL, MySQL, SQLite, OracleDB, CockroachDB, MariaDB, and MS-SQL
- **☁️ Flexible Deployment** - Run locally, install on-premises, or use Directus Cloud service
- **🎨 Completely Extensible** - Built to white-label, easy to customize our modular platform
- **📊 Modern Dashboard** - No-code Vue.js app that's safe and intuitive for non-technical users

---

## 🏗️ Architecture

This repository is organized as a **monorepo** using pnpm workspaces:

```
directus/
├── packages/          # Core packages and modules
├── app/              # Vue.js admin dashboard
├── api/              # Node.js API layer
├── extensions/       # Extension system
└── docs/             # Documentation
```

**Tech Stack:**
- **Runtime:** Node.js 22
- **Package Manager:** pnpm 10+
- **Languages:** TypeScript (75%), Vue.js (23%)
- **Database:** Multi-database support (PostgreSQL, MySQL, SQLite, etc.)

---

## 🚀 Getting Started

### Prerequisites

- Node.js 22
- pnpm 10 or higher

### Installation

```bash
# Clone the repository
git clone https://github.com/William9701/directus.git
cd directus

# Install dependencies
pnpm install

# Build all packages
pnpm build

# Run tests
pnpm test
```

### Development

```bash
# Format code
pnpm format

# Lint code
pnpm lint

# Lint styles
pnpm lint:style

# Run tests with coverage
pnpm test:coverage
```

---

## ☁️ Directus Cloud

[Directus Cloud](https://directus.cloud) allows you to create projects, hosted by the Directus team, from **$15/month**.

**Features:**
- ✅ Self-service dashboard to create and monitor all your projects
- ✅ Everything you need: Directus, database, storage, auto-scaling, and global CDN
- ✅ Select your desired region and provision a new project in ~90 seconds

[Create a Directus Cloud Project →](https://directus.cloud)

---

## 📚 Documentation & Resources

- **[Official Documentation](https://docs.directus.io)** - Comprehensive guides and API reference
- **[Community Forum](https://github.com/directus/directus/discussions)** - Questions and discussions
- **[Discord](https://directus.chat)** - Live chat with the community
- **[GitHub Issues](https://github.com/directus/directus/issues)** - Report bugs and request features
- **[Roadmap](https://github.com/directus/directus/discussions/categories/feature-requests)** - Feature requests and roadmap
- **[Twitter](https://twitter.com/directus)** - Latest news and updates
- **[YouTube](https://youtube.com/c/DirectusVideos)** - Video tutorials

---

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guide](./contributing.md) before submitting Pull Requests.

**Security:** All security vulnerabilities should be reported in accordance with our [Security Policy](./security.md).

**Community Standards:** Please review our [Code of Conduct](./code_of_conduct.md).

---

## 📄 License

Directus is licensed under the **Business Source License (BSL) 1.1** with a permissive additional use grant.

### Free for Most Users

If your organization has **less than $5M in annual revenue and/or funding combined**, you can use Directus freely in any way you'd like. Build that side project, launch your startup, or experiment with the platform — **no strings attached**.

### Enterprise Usage

For larger organizations (**>$5M in annual revenue/funding**) using Directus in production, we require a commercial license. This model helps maintain sustainable development while keeping Directus free for the majority of our community.

### Why This Approach?

This license allows us to:
- ✅ Keep Directus free for individuals, startups, and smaller companies
- ✅ Maintain active development and strong support
- ✅ Continue improving the platform for everyone
- ✅ Stay sustainable as an independent project

[Read Full License →](./license)

---

## 💖 Acknowledgments

Directus is made possible with support from our passionate core team, talented contributors, and amazing GitHub Sponsors. Thank you all!

---

<div align="center">

**Built with ❤️ by the Directus Community**

[⭐ Star this repo](https://github.com/William9701/directus) • [🐦 Follow on Twitter](https://twitter.com/directus) • [💬 Join Discord](https://directus.chat)

</div>

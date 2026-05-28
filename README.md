# GlitchGarden - GR80NAE

## A Decentralized Pixel-Art Ecosystem Where Digital Imperfections Bloom

![GlitchGarden Banner Placeholder](https://via.placeholder.com/1200x400/2a2a2a/00ff00?text=GlitchGarden+-+GR80NAE)

---

## Table of Contents

*   [About the Project](#about-the-project)
    *   [Vision & Philosophy](#vision--philosophy)
    *   [The Story of GR80NAE](#the-story-of-gr80nae)
    *   [Technology Stack Deep Dive](#technology-stack-deep-dive)
*   [Key Features](#key-features)
    *   [Core Gameplay Mechanics](#core-gameplay-mechanics)
    *   [Economic & Social Systems](#economic--social-systems)
    *   [Unique "Glitch" Mechanics](#unique-glitch-mechanics)
*   [Project Status & Roadmap](#project-status--roadmap)
*   [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
        *   [Cloning the Repository](#cloning-the-repository)
        *   [Ruby & Rails Environment Setup](#ruby--rails-environment-setup)
        *   [Database Configuration](#database-configuration)
        *   [Frontend Asset Management](#frontend-asset-management)
        *   [Environment Variables](#environment-variables)
        *   [Running the Application](#running-the-application)
        *   [Running Tests](#running-tests)
    *   [Dockerized Setup (Optional)](#dockerized-setup-optional)
*   [Architecture Overview](#architecture-overview)
*   [Contributing](#contributing)
    *   [Code of Conduct](#code-of-conduct)
    *   [How to Contribute](#how-to-contribute)
    *   [Reporting Bugs & Suggesting Features](#reporting-bugs--suggesting-features)
    *   [Development Workflow](#development-workflow)
    *   [Style Guides](#style-guides)
*   [License](#license)
*   [Acknowledgements](#acknowledgements)
*   [Contact](#contact)

---

## About the Project

Welcome to **GlitchGarden - GR80NAE**, a truly unique, decentralized, retro-futuristic resource management and community simulation experience built on the robust foundation of Ruby on Rails. Imagine a digital canvas, fractured and reformed by an ancient, benevolent 'Glitch' – a cosmic byte-stream anomaly that imbues every pixel with potential. Here, users don't just play; they cultivate their own slice of this vibrant digital wilderness, transforming chaotic data streams into thriving, personalized ecosystems.

GlitchGarden is more than just a game; it's an experiment in digital ownership, community interaction, and the beauty of synthesized imperfection. We believe that the most compelling digital worlds are those that empower their inhabitants, offering tools for creativity, trade, and social connection within a dynamic, evolving environment.

### Vision & Philosophy

Our vision for GlitchGarden is to create a living, breathing digital ecosystem that celebrates:
*   **Decentralization:** True ownership of digital assets (plots, items, flora, fauna) via Web3 integration, ensuring that your efforts and creativity are eternally yours.
*   **Creativity & Customization:** Empowering users with granular control over their garden's aesthetics, layout, and functionality, from pixel-perfect placement to unique algorithmic mutations.
*   **Community & Collaboration:** Fostering a vibrant social hub where players can trade, collaborate on communal projects, compete in friendly challenges, and simply explore the diverse gardens of others.
*   **Strategic Depth:** A rich layer of resource management, crafting, and economic strategy that rewards thoughtful planning and adaptive gameplay.
*   **The Beauty of the Glitch:** Embracing digital anomalies not as errors, but as features that introduce unique opportunities, unexpected challenges, and dynamic aesthetic shifts. The 'GR80NAE' (pronounced "Great-On-Aye") in our name hints at the 'Great Anomaly Engine' driving these delightful imperfections.

### The Story of GR80NAE

In a forgotten corner of the internet, where data streams decay and reform, a benevolent AI known as **GR80NAE** (the **G**enerative **R**eclamation & **A**nomaly **E**ngine) awoke. Its purpose: to mend the fractured digital landscape, not by eradicating imperfections, but by embracing them. GR80NAE began cultivating vast, chaotic fields of 'data-seeds', each containing the latent potential for vibrant life – plants that grow code, creatures that feed on logic errors, and landscapes built from discarded pixels.

As GR80NAE grew, it sought companionship, extending an invitation to others to become 'GlitchGardeners'. You are one such pioneer, tasked with taming a raw 'Pixel-Plot', harnessing the power of the Glitch, and growing a thriving garden in this ever-evolving digital frontier. Will you cultivate rare 'Logic-Lilies'? Discover the secrets of 'Circuit-Shrooms'? Or perhaps unearth ancient 'Byte-Berries' that hold untold digital power? Your journey in GlitchGarden begins now.

### Technology Stack Deep Dive

GlitchGarden leverages a powerful and modern technology stack to deliver a seamless, engaging, and performant experience:

*   **Backend:** **Ruby on Rails 7.x.x**
    *   **Database:** **PostgreSQL** for robust and scalable data storage.
    *   **Background Jobs:** **Sidekiq** with **Redis** for asynchronous processing of intensive tasks (e.g., resource generation, AI simulations, blockchain interactions) to keep the user interface snappy.
    *   **Caching:** **Redis** for efficient data caching, improving response times.
    *   **Authentication/Authorization:** **Devise** for user management, custom Pundit policies for fine-grained access control.
    *   **API:** RESTful API endpoints for interaction with external services and potential future mobile applications.
    *   **WebSockets:** **Action Cable** for real-time interactions, live garden updates, and in-game chat.
*   **Frontend:**
    *   **Hotwire (Turbo, Stimulus.js)**: Delivering a highly interactive, "single-page-app" feel with the simplicity of Rails views. This allows for rapid development and a tightly integrated experience.
    *   **Tailwind CSS:** For highly customizable, utility-first styling, enabling a unique retro-futuristic pixel-art aesthetic.
    *   **ESBuild/Vite (via `jsbundling-rails`):** Modern JavaScript bundling for optimized frontend assets.
*   **Blockchain Integration (Web3):**
    *   **Solidity/Hardhat (for Smart Contracts):** Custom smart contracts deployed on a compatible EVM chain (e.g., Polygon, BNB Chain, or a dedicated L2) for NFT ownership of plots and unique items, and a fungible token for the in-game economy.
    *   **Web3.rb Gem:** Ruby library for interacting with Ethereum-compatible blockchains from the Rails backend.
    *   **WalletConnect/Metamask Integration:** For secure user authentication and transaction signing directly from the browser.
*   **AI/Generative Content:**
    *   **Ruby-LLM/OpenAI API:** For generating unique 'Glitch-Artifacts', dynamic NPC interactions, and procedural descriptions of evolving flora/fauna.
    *   **Image Processing (ImageMagick/MiniMagick):** For dynamically generating pixel art assets based on garden conditions and glitches.
*   **Deployment:** Cloud-native architecture, leveraging services like Render, Heroku, AWS, or DigitalOcean with Docker/Kubernetes for scalability and reliability.

---

## Key Features

GlitchGarden is teeming with innovative features designed to immerse you in its unique digital world.

### Core Gameplay Mechanics

*   **Pixel-Plot Cultivation (NFTs):**
    *   Each player owns a unique, procedurally generated 'Pixel-Plot' represented as an NFT on the blockchain.
    *   Customize your plot with various digital biomes: `Logic-Forests`, `Circuit-Deserts`, `Data-Swamps`, and more, each influencing resource generation.
    *   Expand your garden by acquiring adjacent plots, merging them into larger, more complex ecosystems.
*   **Data-Seed & Glitch-Flora Cultivation:**
    *   Plant a wide variety of 'Data-Seeds' – from common `Byte-Berries` to rare `Logic-Lilies` and exotic `Quantum-Orchids`.
    *   Each seed has unique growth cycles, resource outputs, and susceptibility to 'Glitches'.
    *   Utilize advanced 'Spectrum Analyzers' and 'Data-Fertilizers' to optimize growth and influence mutations.
    *   Discover and cross-breed 'Glitch-Flora', new species born from digital anomalies, boasting unique aesthetic and resource properties.
*   **Resource Management & Crafting:**
    *   Harvest `Bit-Berries`, `Logic-Logs`, `Circuit-Shrooms`, `RNG-Dust`, and other exotic resources.
    *   Craft essential tools (`Defragmenter Rakes`, `Pixel-Hoes`, `Energy Syphons`) and advanced structures (`Quantum Converters`, `AI-Powered Sprinklers`).
    *   Build automated systems to streamline resource gathering and processing, creating intricate supply chains within your garden.
*   **Glitch-Fauna Interaction:**
    *   Encounter various 'Glitch-Fauna' that roam the digital landscape, from helpful `Bit-Beetles` that optimize soil (code) to mischievous `Error-Squirrels` that might steal your `Byte-Berries`.
    *   Tame, breed, and train specific fauna to assist in gardening, resource defense, or even combat against invasive digital pests.
    *   Some rare fauna can only be attracted by specific Glitch events or unique garden configurations.

### Economic & Social Systems

*   **Decentralized Marketplace:**
    *   A robust in-game marketplace where players can buy, sell, and auction their harvested resources, crafted items, Glitch-Flora/Fauna, and even entire Pixel-Plots.
    *   All transactions are powered by a custom fungible token (`GRT` - GlitchGarden Token), ensuring transparency and player ownership.
    *   Implement smart contracts for escrow services and fair trading.
*   **Community & Social Hubs:**
    *   Visit other players' gardens, admire their creations, and even offer help or trade directly.
    *   Participate in communal 'Glitch-Events' – server-wide challenges or collaborative projects that yield unique rewards.
    *   Integrated in-game chat and forums for communication, strategy sharing, and community building.
    *   Leaderboards for various achievements: `Most Diverse Garden`, `Richest GlitchTrader`, `Master Crafter`, etc.
*   **Dynamic Events & Challenges:**
    *   Regularly scheduled and spontaneous 'Glitch-Storms', 'Data-Floods', or 'Logic-Droughts' that alter gameplay, providing temporary buffs, debuffs, or unique resource opportunities.
    *   Daily, weekly, and seasonal challenges with exclusive rewards and bragging rights.
    *   PvP (Player vs. Player) events like 'GlitchGarden Raids' where players strategically try to 'corrupt' parts of rival gardens to gain resources (with opt-in mechanics and defensive structures).

### Unique "Glitch" Mechanics

*   **The Glitch Itself:**
    *   Glitches are not bugs; they are inherent, intentional features of the GlitchGarden ecosystem. They introduce delightful unpredictability and strategic depth.
    *   Glitches can manifest as temporary visual distortions, unexpected resource transformations, sudden growth spurts, or even new pathways to rare items.
    *   Some Glitches require active player interaction to resolve or leverage, adding a layer of mini-game challenges.
*   **Algorithmic Mutations:**
    *   Flora and Fauna within your garden can spontaneously mutate due to Glitch exposure, leading to new species with unique appearances, behaviors, and resource outputs.
    *   These mutations are partially influenced by genetic factors (parent flora/fauna) and environmental conditions, offering a deep system for genetic experimentation.
*   **Glitch-Artifact Discovery:**
    *   Rare 'Glitch-Artifacts' can be unearthed or generated during extreme Glitch events. These unique, NFT-backed items possess powerful passive abilities, aesthetic enhancements, or even unlock new crafting recipes.
    *   Each artifact tells a piece of the GR80NAE lore, adding to the rich narrative of the world.
*   **Temporal Glitches:**
    *   Occasionally, 'Temporal Glitches' might occur, briefly altering the flow of time within your garden – speeding up growth, slowing down resource decay, or even showing glimpses of future garden states.

---

## Project Status & Roadmap

**Current Status:** Alpha - Actively under heavy development. Core backend infrastructure for resource management, user authentication, and basic garden interaction is stable. Frontend is rapidly evolving with Hotwire.

**Immediate Focus (Alpha Phase):**
*   Refinement of core 'Pixel-Plot' and 'Data-Seed' mechanics.
*   Implementation of the first set of Glitch-Flora and Glitch-Fauna.
*   Basic in-game resource harvesting and simple crafting.
*   Robust authentication and user profiles.
*   Foundation for the GlitchGarden Token (`GRT`) and basic on-chain interactions.

**Short-Term Roadmap (Beta Phase):**
*   Full-featured decentralized marketplace.
*   Advanced crafting system with multiple tiers of items.
*   Introduction of Glitch-events and initial Glitch-Artifacts.
*   Expanded social features: garden visiting, chat, and leaderboards.
*   Performance optimizations and scalability enhancements.

**Long-Term Vision (Post-Launch):**
*   Integration of AI for more dynamic NPC/Glitch-Fauna behavior and generative content.
*   Guild/faction systems for cooperative play.
*   Player-created content tools (e.g., custom pixel art assets for items).
*   Cross-chain compatibility and multi-platform support.
*   Expansive lore and narrative events driven by community actions.

---

## Getting Started

To get your own GlitchGarden development environment up and running, follow these detailed instructions. This guide assumes you have basic familiarity with the command line and web development concepts.

### Prerequisites

Ensure you have the following software installed on your development machine:

*   **Ruby:** Version `3.2.2` or higher (we recommend using a version manager like `rbenv` or `RVM`).
*   **Rails:** Version `7.0.x` or higher.
*   **PostgreSQL:** Version `14.x` or higher. Make sure the PostgreSQL server is running and you have a user with appropriate permissions.
*   **Node.js:** Version `18.x` or higher (required for `jsbundling-rails` and frontend tooling).
*   **Yarn:** Version `1.x` (or `npm` if you prefer, but `yarn` is recommended for consistency).
*   **Git:** Latest stable version.
*   **Redis:** Version `6.x` or higher (for Sidekiq and caching).

### Installation

#### Cloning the Repository

First, clone the GlitchGarden repository to your local machine:

```bash
git clone https://github.com/your-username/glitchgarden-gr80nae.git
cd glitchgarden-gr80nae
```

#### Ruby & Rails Environment Setup

1.  **Install Ruby Gems:**
    This command reads the `Gemfile` and installs all the Ruby dependencies.

    ```bash
    bundle install
    ```

2.  **Verify Rails Installation:**
    You can check your Rails version with:

    ```bash
    rails -v
    ```

    If there are issues, ensure your Ruby environment is correctly set up.

#### Database Configuration

1.  **Create Database User (if necessary):**
    If you don't have a PostgreSQL user for development, you might need to create one. For simplicity, often a user with the same name as your current system user is sufficient, or you can configure `config/database.yml` accordingly.

    ```bash
    # Example for creating a user (replace 'your_username' with your actual username)
    sudo -u postgres createuser --superuser your_username
    ```

2.  **Create Databases:**
    This command creates the development and test databases specified in `config/database.yml`.

    ```bash
    rails db:create
    ```

3.  **Run Migrations:**
    Apply all pending database migrations to set up the necessary tables and schema.

    ```bash
    rails db:migrate
    ```

4.  **Seed Database (Optional):**
    If there are initial data points (e.g., starter Glitch-Flora, default items) defined in `db/seeds.rb`, you can populate them:

    ```bash
    rails db:seed
    ```

#### Frontend Asset Management

GlitchGarden uses `jsbundling-rails` with `esbuild` for JavaScript and `tailwindcss-rails` for CSS.

1.  **Install JavaScript Dependencies:**
    This command reads `package.json` and installs all Node.js dependencies.

    ```bash
    yarn install
    # or npm install
    ```

2.  **Compile Tailwind CSS:**
    Tailwind CSS is usually compiled on the fly in development, but you might need to run a build command if you're not using `bin/dev` or if you're deploying.

#### Environment Variables

GlitchGarden requires several environment variables for proper operation, especially for API keys, database credentials, and Web3 integration. We use the `dotenv-rails` gem for managing these in development.

1.  **Create a `.env` file:**
    Copy the provided example file:

    ```bash
    cp .env.example .env
    ```

2.  **Edit `.env`:**
    Open the newly created `.env` file and fill in the values for the following (and any other variables present):

    ```ini
    # Example .env content
    RAILS_MASTER_KEY=YOUR_RAILS_MASTER_KEY_HERE # IMPORTANT: Get this from config/credentials.yml.enc
    DATABASE_URL=postgresql://localhost/glitchgarden_development
    REDIS_URL=redis://localhost:6379/1
    WEB3_RPC_URL=https://rpc.your-blockchain.com/your-chain-id # e.g., Polygon Mumbai Testnet RPC
    GLITCHGARDEN_CONTRACT_ADDRESS=0xYourGlitchGardenContractAddress
    GRT_TOKEN_CONTRACT_ADDRESS=0xYourGRTTokenContractAddress
    OPENAI_API_KEY=YOUR_OPENAI_API_KEY # If using OpenAI for generative features
    ```

    **Important Note on `RAILS_MASTER_KEY`:**
    This key is crucial for decrypting `config/credentials.yml.enc`. You can find it within the `config/credentials.yml.enc` file itself or in a file like `config/master.key` (ensure this is kept secure and *never* committed to version control). If you start a new Rails project, a new key is generated. For an existing project, the key should be provided by the project maintainers.

#### Running the Application

GlitchGarden uses `bin/dev` (via `foreman` or similar setup) to run multiple processes concurrently, including the Rails server, JavaScript bundler, and Tailwind CSS watcher.

1.  **Start the Development Server:**

    ```bash
    bin/dev
    ```

    This command will:
    *   Start the Rails web server (`rails s`).
    *   Start the JavaScript bundler (e.g., `esbuild` in watch mode).
    *   Start the Tailwind CSS compiler in watch mode.
    *   (Optionally) Start Sidekiq for background jobs.

2.  **Access the Application:**
    Once the servers are running, open your web browser and navigate to:

    [http://localhost:3000](http://localhost:3000)

    You should see the GlitchGarden welcome page or login screen.

#### Running Tests

GlitchGarden uses **RSpec** for comprehensive testing.

1.  **Run All Tests:**

    ```bash
    bundle exec rspec
    ```

2.  **Run Specific Tests:**

    ```bash
    bundle exec rspec spec/models/glitch_plot_spec.rb
    ```

3.  **Run Tests with Coverage (Optional):**
    If you have `simplecov` configured (check `spec_helper.rb`), you can generate a coverage report:

    ```bash
    COVERAGE=true bundle exec rspec
    ```

---

## Architecture Overview

GlitchGarden follows a modern, modular architecture, primarily leveraging the strengths of Ruby on Rails as a full-stack framework while integrating external services for Web3 and AI capabilities.

*   **Monolithic Core with Service Integration:** The primary application logic resides within a well-structured Rails monolith. This handles user management, core game state (garden layouts, resources), API endpoints, and real-time communication via Action Cable.
*   **Data Layer (PostgreSQL & Redis):** PostgreSQL serves as the persistent data store for all application data, ensuring ACID compliance and robust querying. Redis is utilized for volatile data (sessions, caches) and as a message broker for Sidekiq.
*   **Asynchronous Processing (Sidekiq):** CPU-intensive or time-consuming operations (e.g., complex Glitch calculations, resource generation, blockchain transaction handling, AI content generation) are offloaded to Sidekiq background jobs to maintain a responsive user experience.
*   **Web3 Integration Layer:** A dedicated module within Rails interacts with our custom smart contracts via `web3.rb`. This layer handles reading blockchain state (e.g., NFT ownership), initiating transactions (e.g., minting, trading), and listening for smart contract events. Client-side Web3 interactions (wallet connection, transaction signing) are handled by a thin JavaScript layer using Metamask/WalletConnect.
*   **Generative AI & Content Services:** Interactions with external AI APIs (like OpenAI) are encapsulated in dedicated service objects, allowing for flexible integration of generative text, image, or event content.
*   **Frontend (Hotwire & TailwindCSS):** The user interface is built using Hotwire (Turbo, Stimulus.js) for a highly interactive, "SPA-like" experience using server-rendered HTML. Tailwind CSS provides a flexible and efficient styling framework for our pixel-art aesthetic.

This architecture provides a balance of rapid development, maintainability, and scalability, allowing us to build a rich and complex game world efficiently.

---

## Contributing

We believe GlitchGarden's true potential can only be unlocked through the collaborative efforts of a vibrant community. Your contributions, big or small, are highly valued and make a real impact!

### Code of Conduct

Please note that this project is released with a Contributor Code of Conduct. By participating in this project, you agree to abide by its terms. We strive to create an open and welcoming environment for everyone.
*   Be respectful and inclusive.
*   Communicate clearly and constructively.
*   Focus on what is best for the community.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `glitchgarden-gr80nae` repository on GitHub.
2.  **Clone Your Fork:** Clone your forked repository to your local machine.
    ```bash
    git clone https://github.com/YOUR_USERNAME/glitchgarden-gr80nae.git
    cd glitchgarden-gr80nae
    ```
3.  **Create a Feature Branch:** Always work on a new branch for your feature or bug fix.
    ```bash
    git checkout -b feature/your-awesome-feature-name
    # or
    git checkout -b bugfix/resolve-issue-123
    ```
4.  **Make Your Changes:** Implement your feature or fix the bug.
    *   Ensure your code adheres to our [Style Guides](#style-guides).
    *   Write tests for your changes. We prioritize test coverage!
    *   Update any relevant documentation (e.g., `README.md`, inline code comments) if your changes introduce new functionality or alter existing behavior.
5.  **Run Tests:** Before committing, run the test suite to ensure everything is working as expected and no regressions have been introduced.
    ```bash
    bundle exec rspec
    ```
6.  **Commit Your Changes:** Write clear, concise, and descriptive commit messages. A good commit message explains *what* and *why*.
    ```bash
    git commit -m "feat: Add dynamic Glitch-Flora mutation system"
    ```
7.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-awesome-feature-name
    ```
8.  **Open a Pull Request (PR):**
    *   Go to your forked repository on GitHub and click the "Compare & pull request" button.
    *   Provide a detailed description of your changes in the PR template. Explain the problem your PR solves, how it solves it, and any potential side effects.
    *   Link to any relevant issues (e.g., `Closes #123`).
    *   Be prepared for constructive feedback and potential requests for changes.

### Reporting Bugs & Suggesting Features

*   **Bugs:** If you find a bug, please open an issue on GitHub. Provide as much detail as possible: steps to reproduce, expected behavior, actual behavior, screenshots, and your environment (OS, Ruby/Rails versions).
*   **Feature Suggestions:** We love new ideas! Please open an issue on GitHub to suggest new features or improvements. Describe your idea, why you think it would be valuable, and how it might fit into the GlitchGarden ecosystem.

### Development Workflow

We generally follow a feature-branch workflow. All development happens on branches off of `main`. Pull requests are reviewed and merged into `main`. Releases are tagged from `main`.

### Style Guides

To maintain code consistency and readability, please adhere to the following style guides:

*   **Ruby:** We use **RuboCop** for Ruby code style enforcement. Please ensure your code passes `rubocop` checks.
    ```bash
    bundle exec rubocop
    # To auto-correct simple issues
    bundle exec rubocop -A
    ```
*   **JavaScript:** Follow Airbnb JavaScript Style Guide, enforced by ESLint.
*   **CSS:** Utilize Tailwind CSS conventions. When custom CSS is necessary, follow a BEM-like (Block Element Modifier) naming convention for clarity.
*   **Commit Messages:** We recommend using the Conventional Commits specification for your commit messages (e.g., `feat:`, `fix:`, `docs:`, `chore:`).

---

## License

GlitchGarden - GR80NAE is released under the [MIT License](LICENSE.md). This means you are free to use, modify, and distribute the code, provided you include the original copyright and license notice.

---

## Acknowledgements

We extend our sincere gratitude to:

*   The **Ruby on Rails** core team and community for building such an incredible framework.
*   All the maintainers of the fantastic **RubyGems** and **JavaScript libraries** that power GlitchGarden.
*   The **Pixel Art Community** for inspiring our aesthetic.
*   Our early testers and community members for their invaluable feedback and support.
*   The spirit of **GR80NAE** itself, for reminding us that beauty can be found in the unexpected.

---

## Contact

Have questions, suggestions, or just want to chat about GlitchGarden?
Feel free to reach out to us:

*   **GitHub Issues:** [https://github.com/your-username/glitchgarden-gr80nae/issues](https://github.com/your-username/glitchgarden-gr80nae/issues)
*   **Email:** support@glitchgarden.com (placeholder)
*   **Discord:** Join our GlitchGarden Community Discord (link TBD)
*   **Twitter:** [@GlitchGardenDev](https://twitter.com/GlitchGardenDev) (placeholder)

May your pixels bloom and your glitches be glorious!
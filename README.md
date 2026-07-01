# Tokyo Night for COSMIC Desktop

A faithful, pixel-perfect port of the official **Tokyo Night** color palette to the Rust-based **COSMIC Desktop Environment**.

This repository provides full-desktop appearance theme files (`cosmic-settings.ron`) and terminal profiles (`cosmic-term.ron`) for the three main variants of Tokyo Night.

![Showcase](https://raw.githubusercontent.com/folke/tokyonight.nvim/main/assets/tokyonight.png)

---

## 🎨 Theme Variants

### 1. Tokyo Night Storm (Default Dark)
* Background: `#24283b`
* A balanced, slightly lighter dark theme with high contrast and vibrant accents.

### 2. Tokyo Night Night (Pitch Dark)
* Background: `#1a1b26`
* A darker, deeper navy background for reduced eye strain at night.

### 3. Tokyo Night Moon (Cool Bluish-Dark)
* Background: `#222436`
* A gorgeous blue-grey variant with custom pastel accents.

---

## ⚙️ Installation / Setup

### 🖥️ COSMIC Desktop & App Styling
1. Open **COSMIC Settings** (or type `cosmic-settings` in your runner/terminal).
2. Go to **Desktop** -> **Appearance**.
3. Under the **Theme** section, click the **Import** button.
4. Browse to the variant you want (e.g. `themes/tokyo-night-night/`) and select **`cosmic-settings.ron`**.
5. Select the imported theme to apply it globally.

### 🐚 COSMIC Terminal
1. Open **COSMIC Terminal**.
2. Go to **View** -> **Color schemes...**
3. Click the **Import** button.
4. Browse to the variant you want (e.g. `themes/tokyo-night-night/`) and select **`cosmic-term.ron`**.
5. Select the imported color scheme to apply it.

---

## 📜 Color Palette Details

All color mappings are derived directly from the official source of [folke/tokyonight.nvim](https://github.com/folke/tokyonight.nvim):
* **Accents**: Blue (`#7aa2f7`), Magenta (`#bb9af7`), Cyan (`#7dcfff`), Green (`#9ece6a`), Yellow (`#e0af68`), Red (`#f7768e`).
* **Semantic UI Mapping**: Accent colors map to accent buttons and window borders; backgrounds map to `neutral_0`-`neutral_3` for container depths, and text colors map to `neutral_6`-`neutral_10` for optimal contrast.

---

## 🤝 Contributing

Contributions, bug reports, and accent suggestions are welcome! Feel free to open an issue or submit a pull request if you notice any UI inconsistencies.

Licensed under the MIT License.

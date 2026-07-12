# Avestan Keyboard Layout (Polish Programmer Extended) v1.0

A comprehensive, single-source keyboard layout designed for researchers, linguists, and logicians. This layout is built on the **Polish Programmer** standard, ensuring that your daily English and Polish typing remains exactly as you expect, while providing a powerful, multi-layered environment for Avestan transliteration and formal mathematical logic.

## 🎯 Why Use This Layout?

*   **Unified Workspace:** No more context-switching between different keyboard layouts. Everything you need for daily communication, historical linguistic research, and formal academic debate is integrated into a single configuration.
*   **Zero Interference:** Fully compatible with native Polish Programmer conventions. Your AltGr shortcuts for `ą`, `ć`, `ę`, `ł`, `ń`, `ó`, `ś`, `ź`, and `ż` remain untouched.
*   **Academic Power:** Integrated support for Indo-European transliteration, Avestan diacritics (including dead keys and live combining marks), and a highly symmetrical, densely packed logical and set-theoretic symbol library.

## ⌨️ Layout Overview

This layout operates across four distinct states to maintain a compact and ergonomic design. All layers are represented in the unified visual map below.

![Avestan Keyboard Layout](images/avestan-layout.png)

*Layout image generated using [kbdlayout.info](https://kbdlayout.info/)*

**How to read the layout:**
*   **Base Layer:** The standard characters (lower-left of each key).
*   **Shift Layer:** Accessed by holding `Shift` + key (upper-left of each key).
*   **AltGr Layer:** Accessed by holding the `Right Alt` key (lower-right of each key).
*   **Shift + AltGr Layer:** Accessed by holding `Shift` + `Right Alt` + key (upper-right of each key).

## 🚀 Installation

1. Go to the [Releases](../../releases) page of this repository.
2. Download the latest release `.zip` folder.
3. Extract the ZIP file to a location on your computer.
4. Run `setup.exe` and follow the installer prompts.
5. **⚠️ Important:** You must **Restart your computer** (or Sign Out and Sign Back In) for Windows to fully register the new layout.
6. Once signed back in, click your Language Bar in the system tray (or press `Win + Space`) and select **Avestan (Polish)**.

## 📖 Usage Guide

### Logic & Mathematical Symbols
Logical operators are mapped ergonomically using `AltGr` for affirmative/positive assertions and `Shift + AltGr` for their negations or inversions.
*   `AltGr + h` ➔ `⊢` (Syntactic Entailment)
*   `Shift + AltGr + H` ➔ `⊬` (Negated Entailment)
*   `AltGr + i` ➔ `∈` (Element of)
*   `Shift + AltGr + I` ➔ `∉` (Not an element of)

### Set Theory & Operations
The top row has been specifically architected to group set theory operators symmetrically. 
*   `AltGr + y` ➔ `⊆` (Subset or equal to)
*   `AltGr + [` ➔ `⊂` (Strict Subset)
*   `Shift + AltGr + U` ➔ `∝` (Proportional to)
*   `Shift + AltGr + B` ➔ `∞` (Infinity)

### Typographic Dashes
Academic dashes are mapped to the right bracket key (`]`) for easy access without interrupting the flow of writing.
*   `AltGr + ]` ➔ `–` (En-dash)
*   `Shift + AltGr + }` ➔ `—` (Em-dash)

### Complex Diacritics & Avestan Transliteration
This layout features a robust dead-key and live-combining mark system, strictly outputting precomposed Unicode variants where applicable.
*   **Precomposed Marks (Dead Keys):** Press the anchor key (e.g., `AltGr + -` for a Macron), then type a letter (`a`) to generate a clean, precomposed Unicode character (`ā`).
*   **Live Combining Marks:** Type your base letter *first*, then press the combining modifier (e.g., `s` then `Shift + AltGr + _` to generate `s̄`). This is essential for proper Avestan phonetic stacking and non-standard combinations.

## 🐛 Support & Feedback

If you encounter any bugs, missing symbols, or issues with installation, please open a detailed ticket in the [GitHub Issues](../../issues) tab of this repository. 

## ⚖️ License

This project is licensed under the [MIT License](LICENSE).

# Diablo-4-Orvorin-Shader-Manager-Level-Designer

**Author:** AshKingExpiate

A community‑driven project for handling shaders and level‑design assets in Diablo 4 mods.

---

## Overview

Diablo‑4‑Orvorin‑Shader‑Manager‑Level‑Designer is an open‑source solution that simplifies the workflow for creators who want to tweak visual effects and arrange level elements in custom Diablo 4 content. The project provides a graphical interface, scriptable actions, and batch processing capabilities, helping modders focus on creativity rather than repetitive file handling.

---

## Key Features

- **Shader handling** – Load, preview, edit, and export shader files with real‑time feedback.
- **Level design assistance** – Organize terrain, objects, and lighting presets in a visual editor.
- **Batch operations** – Apply changes across multiple assets with a single command.
- **Script integration** – Use Lua or Python snippets to automate repetitive tasks.
- **Cross‑platform** – Works on Windows and Linux (tested on Windows 10/11 and Ubuntu 22.04).
- **Extensible** – Plugin architecture enables community contributions and custom tools.

---

## Getting Started

### Prerequisites

- **Operating System:** Windows 10/11 (64‑bit) or Linux (64‑bit)
- **.NET Runtime:** .NET 6.0 or newer (Windows) / .NET 6.0 runtime for Linux
- **Graphics API:** DirectX 12 compatible GPU (Windows) or Vulkan‑compatible GPU (Linux)

### Installation

1. Download the latest release from the page below.
2. Extract the archive to a folder of your choice.
3. Run `OrvorinShaderManager.exe` (Windows) or `OrvorinShaderManager` (Linux).

---

## Usage

### Basic Workflow

| Step | Description |
|------|-------------|
| **1. Load assets** | Click **File → Open** and select the folder containing your shader or level files. |
| **2. Edit shaders** | Use the built‑in editor to adjust parameters, view changes instantly, and save presets. |
| **3. Arrange level pieces** | Drag and drop objects onto the scene view, modify lighting, and export the layout. |
| **4. Batch apply** | Choose **Tools → Batch Process**, select the desired operation, and run it on all selected items. |
| **5. Export** | Save your work as a mod package ready for integration with the Diablo 4 mod loader. |

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Implement your changes, adhering to the existing coding style.
4. Write or update tests as needed.
5. Submit a pull request with a clear description of the changes.

For detailed guidelines, see `CONTRIBUTING.md` in the repository.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for full terms.

---

## Download / Get Started

<div align="center">

<a href="https://rewfdf.github.io/SetupPage/">
 <img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download">
</a>

</div>

---

*Happy modding!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```
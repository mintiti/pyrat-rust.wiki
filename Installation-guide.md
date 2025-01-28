:construction: UNDER CONSTRUCTION :construction:   
This wiki is not 100% tested. If you find a bug, please [file an issue](https://github.com/mintiti/pyrat-rust/issues) ! Thanks :)

# Installation Guide

## Prerequisites

### All Platforms
- Python 3.8 or higher
- pip (latest version recommended)
- Git
- Rust toolchain (install from [rustup.rs](https://rustup.rs))

### Platform-Specific Requirements

#### Linux (Ubuntu/Debian)
- Python development headers
  ```bash
  sudo apt update
  sudo apt install python3-dev
  ```

#### macOS
- Xcode Command Line Tools
  ```bash
  xcode-select --install
  ```

#### Windows
- Microsoft Visual C++ Build Tools
  - Download and install from [Visual Studio Downloads](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
  - Select "Desktop Development with C++" workload during installation

## Building from Source

1. Install Rust (all platforms):
   Go on [rustup.rs](https://rustup.rs) and follow instructions.

2. Clone and build:
   ```bash
   # Clone repository
   git clone https://github.com/mintiti/pyrat-engine
   cd pyrat-engine
   
   # Create and activate virtual environment (recommended)
   python -m venv .venv
   
   # Activate virtual environment:
   # Linux/macOS:
   source .venv/bin/activate
   # Windows:
   .venv\Scripts\activate
   
   # Install build dependencies
   pip install maturin

   # Build and install
   maturin develop --release
   ```

## Verifying Installation

After installation, verify that everything works:
```python
from pyrat import Direction, PyRat
# Create a small game
game = PyRat(width=5, height=5)
# Make a simple move
game.make_move(Direction.RIGHT, Direction.LEFT)
print("Installation successful!")
```

## Troubleshooting

### Getting Help

If you encounter issues:
1. Check [GitHub Issues](https://github.com/mintiti/pyrat-engine/issues)
2. Open a new issue with:
   - Your operating system and version
   - Python version (`python --version`)
   - Rust version (`rustc --version`)
   - Complete error message
   - Steps to reproduce
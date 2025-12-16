# libtorch-builds

Pre-built libtorch (PyTorch C++ library) binaries for platforms not officially supported by PyTorch.

## Overview

PyTorch only provides official pre-built libtorch binaries for:
- Linux x86_64 (CPU and CUDA)
- macOS x86_64 (CPU only)
- macOS ARM64 (CPU only)
- Windows x86_64 (CPU and CUDA)

This repository provides pre-built libtorch binaries for additional platforms:

| Platform | Architecture | Status |
|----------|-------------|--------|
| Linux | ARM64 (aarch64) | ✅ Available |

## Downloads

Pre-built binaries are available as GitHub Release assets. Each release corresponds to a specific PyTorch version.

### Latest Release

```bash
# Linux ARM64
curl -LO https://github.com/mlOS-foundation/libtorch-builds/releases/download/v2.5.1/libtorch-linux-aarch64-2.5.1.tar.gz
tar -xzf libtorch-linux-aarch64-2.5.1.tar.gz
```

## Usage with MLOS Core

To build MLOS Core with PyTorch support on Linux ARM64:

```bash
# Download libtorch
curl -LO https://github.com/mlOS-foundation/libtorch-builds/releases/download/v2.5.1/libtorch-linux-aarch64-2.5.1.tar.gz
tar -xzf libtorch-linux-aarch64-2.5.1.tar.gz

# Build Core with PyTorch support
export LIBTORCH_DIR=$(pwd)/libtorch
make all ENABLE_PYTORCH=1 LIBTORCH_DIR=$LIBTORCH_DIR
```

## Building from Source

The GitHub Actions workflow builds libtorch from PyTorch source on self-hosted ARM64 runners.

### Build Requirements

- Ubuntu 22.04 or later
- CMake 3.18+
- Python 3.10+
- GCC 11+ or Clang 14+
- 16GB+ RAM (for building)
- ~50GB disk space

### Manual Build

```bash
# Clone PyTorch
git clone --recursive https://github.com/pytorch/pytorch.git
cd pytorch
git checkout v2.5.1
git submodule sync
git submodule update --init --recursive

# Install Python dependencies
pip install -r requirements.txt
pip install pyyaml typing_extensions

# Configure and build
export USE_CUDA=0
export USE_DISTRIBUTED=0
export USE_MKLDNN=1
export BUILD_SHARED_LIBS=ON
export CMAKE_BUILD_TYPE=Release

python setup.py build --cmake-only

# Build libtorch
cmake --build build --target torch --config Release -j$(nproc)

# Package
mkdir -p libtorch/{lib,include,share}
cp -r build/lib/* libtorch/lib/
cp -r torch/include/* libtorch/include/
cp -r torch/share/* libtorch/share/
```

## Release Schedule

New releases are created when:
1. A new stable PyTorch version is released
2. Build fixes or optimizations are needed
3. New platforms are added

## License

The libtorch binaries are distributed under the same license as PyTorch:
- BSD-3-Clause License

See [LICENSE](LICENSE) for details.

## Contributing

Contributions welcome! Please open an issue or PR for:
- Build improvements
- New platform support requests
- Bug fixes

## Related Projects

- [PyTorch](https://github.com/pytorch/pytorch) - The official PyTorch repository
- [MLOS Core](https://github.com/mlOS-foundation/core) - mlOS inference runtime (uses libtorch)

# Installation

SERP 0.12.5 ships two system packages:

| Package | Contents |
|---|---|
| `serp` | Versioned runtime shared libraries. |
| `serp-dev` | Headers, CMake packages, `serpgen`, test/UI SDK files, runtime tools, and the standalone `serpai` host. Depends on `serp`. |

Install `serp-dev` on development and CI machines. Runtime-only deployments may install `serp` alone.

## macOS — Homebrew

```bash
brew tap OleksandrGeronime/serp
brew trust OleksandrGeronime/serp
brew install OleksandrGeronime/serp/serp-dev
```

Runtime only:

```bash
brew install OleksandrGeronime/serp/serp
```

The tap provides Apple Silicon and Intel archives. Upgrade with:

```bash
brew update
brew upgrade OleksandrGeronime/serp/serp-dev
```

## Ubuntu / Debian

Download both amd64 packages from [GitHub Releases](https://github.com/OleksandrGeronime/serp/releases):

```bash
VERSION=0.12.5
wget "https://github.com/OleksandrGeronime/serp/releases/download/v${VERSION}/serp_${VERSION}_amd64.deb"
wget "https://github.com/OleksandrGeronime/serp/releases/download/v${VERSION}/serp-dev_${VERSION}_amd64.deb"
sudo dpkg -i "serp_${VERSION}_amd64.deb" "serp-dev_${VERSION}_amd64.deb"
sudo apt-get install -f
```

## Verify

```bash
serpgen --version
serpai --version
```

For CMake consumers:

```cmake
find_package(Serp REQUIRED CONFIG)
target_link_libraries(my_service PRIVATE Serp::core Serp::logger)
```

Generated projects normally own their CMake wiring and select the necessary transport/runtime targets automatically.

## VS Code extension

Install **SERP** by publisher `OleksandrGeronime` from the VS Code Marketplace. The extension is versioned with the framework but published separately from the Homebrew/`.deb` release pipeline.

## Native target SDKs

The host package does not replace cross-compilation SDKs. Build iOS/Android/AAOS SDK slices from the source tree with the platform scripts documented in [Product Targets](Product-Targets); they install under `~/.serp/sdk/`.

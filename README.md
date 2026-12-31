# aur_archapps

Prebuilt Arch Linux and CachyOS (`x86_64`) apps. No compiling required.

## Apps

| App | Package | Version | Download |
| --- | --- | --- | --- |
| [`Ayugram/`](Ayugram/) | `ayugram-desktop-bin` | `7.6.0-1` | [`.pkg.tar.zst`](https://github.com/faryx/aur_archapps/releases/latest/download/ayugram-desktop-bin-7.6.0-1-x86_64.pkg.tar.zst) |

## Install

### Option 1: Add repo (gets updates via `pacman -Syu`)

```bash
sudo tee -a /etc/pacman.conf >/dev/null <<'EOF'

[aur_archapps]
SigLevel = Optional TrustAll
Server = https://github.com/faryx/aur_archapps/releases/latest/download
EOF
sudo pacman -Sy aur_archapps/ayugram-desktop-bin
```

### Option 2: Install once (no config changes)

```bash
curl -fL -o /tmp/ayugram.pkg.tar.zst https://github.com/faryx/aur_archapps/releases/latest/download/ayugram-desktop-bin-7.6.0-1-x86_64.pkg.tar.zst && \
sudo pacman -U /tmp/ayugram.pkg.tar.zst && \
rm -f /tmp/ayugram.pkg.tar.zst
```

## Update or remove

```bash
sudo pacman -Syu                      # update (if repo added)
sudo pacman -Rns ayugram-desktop-bin  # uninstall
```

## Build from source

```bash
git clone https://github.com/faryx/aur_archapps.git
cd aur_archapps/Ayugram
makepkg -si
```

Checksums (`SHA256SUMS`) are available on the [Releases](https://github.com/faryx/aur_archapps/releases/latest) page. Packages are unsigned.

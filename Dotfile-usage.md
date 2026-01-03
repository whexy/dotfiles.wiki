# Dotfiles

These dotfiles settings are cross-platform. I tried my best effort to make them clean and modular.

They can be built for multiple targets:

- macOS machines with nix-darwin
- NixOS machines
- Non-NixOS Linux machines (e.g., regular Ubuntu machine) with nix through home-manager

To apply the settings on non-NixOS Linux machines:

```
curl --proto '=https' --tlsv1.2 -sSf -L https://artifacts.nixos.org/experimental-installer | sh -s -- install
nix run home-manager -- switch --flake github:whexy/dotfiles#whexy@linux
```
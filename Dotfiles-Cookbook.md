## Apply dotfiles to non-NixOS Linux system

Use the official [nix-installer](https://github.com/NixOS/nix-installer) to install Nix.

```
curl --proto '=https' --tlsv1.2 -sSf -L https://artifacts.nixos.org/experimental-installer | \
  sh -s -- install
```

Apply to current user.


```
# Linux x86_64
nix run home-manager -- switch --flake github:whexy/dotfiles#linux --impure

# Linux ARM
nix run home-manager -- switch --flake github:whexy/dotfiles#linux-aarch64 --impure
```
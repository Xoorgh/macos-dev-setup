```markdown
# Full Nix + Home Manager + AeroSpace Setup Guide  
**Omarchy-like Experience on Apple Silicon MacBook with LazyVim + .NET/C# Development**

This is a **complete, ready-to-copy** guide for your new M-series MacBook.  
It gives you:
- Declarative Nix + nix-darwin (system)
- Home Manager (user dotfiles, tools, Neovim)
- AeroSpace + Karabiner (Hyprland-like tiling + keyboard navigation)
- LazyVim (exactly as you use on Omarchy Linux)
- `mise` as your tool/version manager (identical workflow to your Linux setup)
- Vivaldi browser
- ncspot (terminal Spotify)
- Everything for professional .NET/C# development **without forcing the team to use `nix develop`**

---

## Step 0: Prerequisites
- Fresh or factory-reset MacBook (Apple Silicon M1–M4)
- Internet connection
- Admin password ready
- Run this once in Terminal to get your username:  
  ```bash
  whoami
  ```

---

## Step 1: Install Nix (Determinate Systems)

```bash
curl --proto '=https' --tlsv1.2 -sSf -L https://install.determinate.systems/nix | sh -s -- install
```

- Answer **no** when asked about Determinate Nix (important for nix-darwin).
- Restart shell:  
  ```bash
  exec zsh
  ```
- Verify:  
  ```bash
  nix run nixpkgs#hello
  ```

---

## Step 2: Create Your Declarative Config

```bash
mkdir ~/nix-darwin-config && cd ~/nix-darwin-config
```

### Create `flake.nix`

```bash
cat > flake.nix << 'EOF'
{
  description = "Omarchy-on-macOS with Nix + Home Manager + .NET";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixpkgs-unstable";
    nix-darwin.url = "github:LnL7/nix-darwin";
    nix-darwin.inputs.nixpkgs.follows = "nixpkgs";

    home-manager.url = "github:nix-community/home-manager";
    home-manager.inputs.nixpkgs.follows = "nixpkgs";
  };

  outputs = { self, nix-darwin, nixpkgs, home-manager, ... }:
  let
    system = "aarch64-darwin";
    username = "YOUR_MACOS_USERNAME";   # ← REPLACE with output of `whoami`
  in
  {
    darwinConfigurations."macbook" = nix-darwin.lib.darwinSystem {
      inherit system;
      modules = [
        ./configuration.nix
        home-manager.darwinModules.home-manager
        {
          home-manager.useGlobalPkgs = true;
          home-manager.useUserPackages = true;
          home-manager.users.${username} = import ./home.nix;
        }
      ];
    };
  };
}
EOF
```

**Replace `YOUR_MACOS_USERNAME`** with the real username now.

### Create `configuration.nix` (System)

```bash
cat > configuration.nix << 'EOF'
{ pkgs, ... }:

{
  system.stateVersion = 5;

  homebrew = {
    enable = true;
    onActivation.cleanup = "uninstall";
    taps = [ "felixkratz/formulae" ];
    casks = [
      "aerospace"
      "karabiner-elements"
      "wezterm"
      "vivaldi"
      "font-hack-nerd-font"
    ];
    brews = [ "borders" ];
  };

  # Keep this minimal — everything user-level goes to home-manager
  environment.systemPackages = with pkgs; [ ];
}
EOF
```

### Create `home.nix` (User + Dev Tools)

```bash
cat > home.nix << 'EOF'
{ pkgs, ... }:

{
  home.stateVersion = "24.11";

  # CLI tools you will use daily (including mise for .NET)
  home.packages = with pkgs; [
    mise          # ← your preferred version manager (same as Linux)
    ncspot
    ripgrep
    fd
    fzf
    bat
    delta
    lazygit
    git
    # Add more later (rustup, node, etc.) as needed
  ];

  # Shell
  programs.zsh.enable = true;

  # Git
  programs.git = {
    enable = true;
    userName = "Your Name";
    userEmail = "you@example.com";
  };

  # Neovim (base — LazyVim will be bootstrapped next)
  programs.neovim = {
    enable = true;
    defaultEditor = true;
    vimAlias = true;
    viAlias = true;
  };

  # Optional: mise auto-activation in zsh (highly recommended)
  programs.mise = {
    enable = true;
    enableZshIntegration = true;
  };
}
EOF
```

---

## Step 3: Build the System

```bash
nix flake update
darwin-rebuild switch --flake .
```

This installs **everything** (AeroSpace, Vivaldi, mise, ncspot, Neovim, etc.).

---

## Step 4: Karabiner-Elements (Caps Lock → Ctrl+Alt)

```bash
mkdir -p ~/.config/karabiner
cat > ~/.config/karabiner/karabiner.json << 'EOF'
{
    "profiles": [
        {
            "name": "Default profile",
            "selected": true,
            "simple_modifications": [
                {
                    "from": { "key_code": "caps_lock" },
                    "to": [{ "key_code": "left_option", "modifiers": ["left_control"] }]
                }
            ]
        }
    ]
}
EOF
```

- Open Karabiner-Elements from Spotlight → grant Accessibility & Input Monitoring permissions.
- Log out and back in (or restart Karabiner).

---

## Step 5: AeroSpace (Tiling WM)

```bash
mkdir -p ~/.config
cat > ~/.aerospace.toml << 'EOF'
after-startup-command = [
  'exec-and-forget borders active_color=0xffe1e3e4 inactive_color=0xff494d64 width=5.0'
]

start-at-login = true

enable-normalization-flatten-containers = true
enable-normalization-opposite-orientation-for-nested-containers = true

accordion-padding = 30
default-root-container-layout = 'tiles'
default-root-container-orientation = 'auto'

on-focused-monitor-changed = ['move-mouse monitor-lazy-center']
automatically-unhide-macos-hidden-apps = true

[key-mapping]
    preset = 'qwerty'

[gaps]
    inner.horizontal = 4
    inner.vertical =   4
    outer.left =       6
    outer.bottom =     6
    outer.top =        6
    outer.right =      6

[mode.main.binding]
    ctrl-alt-slash = 'layout tiles horizontal vertical'
    ctrl-alt-comma = 'layout accordion horizontal vertical'

    ctrl-alt-h = 'focus left'
    ctrl-alt-j = 'focus down'
    ctrl-alt-k = 'focus up'
    ctrl-alt-l = 'focus right'

    ctrl-alt-shift-h = 'move left'
    ctrl-alt-shift-j = 'move down'
    ctrl-alt-shift-k = 'move up'
    ctrl-alt-shift-l = 'move right'

    ctrl-alt-minus = 'resize smart -50'
    ctrl-alt-equal = 'resize smart +50'

    ctrl-alt-1 = 'workspace 1'
    ctrl-alt-2 = 'workspace 2'
    ctrl-alt-3 = 'workspace 3'
    ctrl-alt-4 = 'workspace 4'
    ctrl-alt-5 = 'workspace 5'
    ctrl-alt-6 = 'workspace 6'
    ctrl-alt-7 = 'workspace 7'
    ctrl-alt-8 = 'workspace 8'
    ctrl-alt-9 = 'workspace 9'

    ctrl-alt-e = 'workspace e'
    ctrl-alt-m = 'workspace m'
    ctrl-alt-c = 'workspace c'
    ctrl-alt-b = 'workspace b'
    ctrl-alt-s = 'workspace s'
    ctrl-alt-z = 'workspace z'

    ctrl-alt-shift-1 = 'move-node-to-workspace 1'
    ctrl-alt-shift-2 = 'move-node-to-workspace 2'
    ctrl-alt-shift-3 = 'move-node-to-workspace 3'
    ctrl-alt-shift-4 = 'move-node-to-workspace 4'
    ctrl-alt-shift-5 = 'move-node-to-workspace 5'
    ctrl-alt-shift-6 = 'move-node-to-workspace 6'
    ctrl-alt-shift-7 = 'move-node-to-workspace 7'
    ctrl-alt-shift-8 = 'move-node-to-workspace 8'
    ctrl-alt-shift-9 = 'move-node-to-workspace 9'

    ctrl-alt-tab = 'workspace-back-and-forth'
    ctrl-alt-f = 'fullscreen'
    ctrl-alt-w = 'close'
    ctrl-alt-enter = 'exec-and-forget open -na wezterm'

    cmd-h = []
    cmd-alt-h = []

    ctrl-alt-esc = [ 'reload-config', 'mode main' ]
EOF
```

Restart AeroSpace (or log out/in).

---

## Step 6: Bootstrap LazyVim

```bash
mv ~/.config/nvim{,.bak} 2>/dev/null || true
git clone https://github.com/LazyVim/starter ~/.config/nvim
rm -rf ~/.config/nvim/.git

nvim
```

First launch will install all plugins (internet required).

---

## Step 7: .NET / C# Development with `mise`

You now have `mise` (exactly like on your Linux Omarchy setup).

1. Create a project-level or global config:
   ```bash
   mkdir -p ~/.config/mise
   cat > ~/.config/mise/config.toml << 'EOF'
   [tools]
   dotnet = "latest"   # or "8.0", "9.0", etc.
   EOF
   ```

2. Install:
   ```bash
   mise install
   ```

3. Verify:
   ```bash
   dotnet --version
   ```

`mise` automatically adds shims to your PATH (thanks to `programs.mise` in home.nix).  
You can now use `mise use dotnet@8.0` per-project exactly as on Linux.  
LazyVim’s C# LSP (OmniSharp / Roslyn) will pick up the SDK from mise.

**Future updates**:
- `mise upgrade`
- Add more tools: `mise use node@latest python@latest` etc.

---

## Daily Commands

```bash
# Rebuild after editing any .nix file
darwin-rebuild switch --flake ~/nix-darwin-config

# Update all packages/inputs
nix flake update && darwin-rebuild switch --flake ~/nix-darwin-config

# Quick home-manager only (rarely needed)
home-manager switch
```

You now have a **fully declarative, reproducible, keyboard-first** macOS setup that feels like Omarchy Linux — with native .NET/C# support via mise.

Welcome to the best of both worlds!  
If you want to version-control the `nix-darwin-config` folder, add more languages, or make LazyVim config fully declarative inside the flake, just say the word.
```

Copy the entire block above into `setup-guide.md` on your new MacBook and follow it line by line.

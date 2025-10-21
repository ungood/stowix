# Stowix

> "The impediment to action advances action. What stands in the way becomes the way." — Marcus Aurelius

Stowix aims to solve one of the challenges with using [Home Manager](https://github.com/nix-community/home-manager): configuration files managed by Home Manager are linked to the nix store, which is readonly. This makes it difficult to use the built-in configuration UIs that most tools provide. Stowix solves this by creating writable clones of the home-manager created files, and providing utilities for detecting drift so the home configuration can be updated.

## The Problem

When using Home Manager, your configuration files (like `~/.config/kitty/kitty.conf` or `~/.gitconfig`) are symlinks to readonly files in the `/nix/store`. This creates friction when you want to:

- Use a GUI configuration tool that expects to write to config files
- Experiment with settings interactively before committing them to your Nix configuration
- Temporarily modify a configuration without rebuilding your entire home environment

**Related discussions:**
- [Home Manager Issue #3090](https://github.com/nix-community/home-manager/issues/3090) - Discussion about writable config files
- [NixOS Discourse: Editable dotfiles](https://discourse.nixos.org/t/managing-dotfiles-with-home-manager/1471) - Community discussion on dotfile management approaches

## How It Works

Stowix creates a two-way relationship between your readonly Home Manager configurations and writable copies:

1. **Clone Creation**: When you mark a configuration for cloning, Stowix copies the readonly file from `/nix/store` to a writable location
2. **Drift Detection**: The `stowix diff` command shows you what has changed between your modified copy and the Home Manager source
3. **Sync Back**: When you're happy with your changes, update your Home Manager configuration and reset the clone

This workflow lets you use GUI tools and experiment freely, while maintaining the declarative benefits of Nix.

## Installation

*(Coming soon - this project is in early development)*

```nix
# Example future usage in your home.nix
{
  imports = [ inputs.stowix.homeManagerModules.default ];

  stowix.enable = true;
}
```

## Usage

```bash
# View all files with drift
stowix diff

# View diff for a specific file
stowix diff ~/.config/kitty/kitty.conf

# Reset a modified clone back to the Nix store version
stowix reset ~/.config/kitty/kitty.conf

# Reset all clones
stowix reset --all
```

## Implementation Plan

The eventual goal of this project will be to merge a PR into Home Manager, but for now a standalone flake will suffice. Here's the general plan for implementation:

1. **Core Clone Mechanism**: Implement a `stowix` configuration block with a 'clone' option which creates a writable clone of files in the nix store
2. **CLI Tool**: Implement a `stowix` command with the following subcommands:
   - `diff`: Displays the diff between the writable clone and the stored file. If no parameter given, displays all files with changes
   - `reset`: Resets the clone to the content located in the nix store. Asks for confirmation
   - `sync`: Helps update Home Manager config with changes from clones
3. **Home Manager Integration**: Provide a `clone` option for existing options that create files like `home.file` and `xdg.configFile`
4. **Auto-clone Feature**: Implement an `auto-clone` option that applies the clone option to all Home Manager controlled files

## Alternatives

### [mkOutOfStoreSymlink](https://github.com/nix-community/home-manager/blob/master/modules/lib/file-type.nix)
Home Manager's `mkOutOfStoreSymlink` function allows you to create symlinks to files outside the Nix store. However, this doesn't solve the core problem: you still need to choose between having Home Manager manage your config (readonly) OR manually managing it (writable). You can't have both. Stowix lets you maintain your declarative Nix configuration while still making temporary interactive changes.

### [GNU Stow](https://www.gnu.org/software/stow/)
GNU Stow is a symlink farm manager for managing dotfiles. While excellent for general dotfile management, it doesn't integrate with Nix/Home Manager's declarative configuration model or help with the readonly store issue.

### [chezmoi](https://www.chezmoi.io/)
chezmoi is a sophisticated dotfile manager with templating and encryption features. Like Stow, it's a standalone solution that doesn't integrate with the Nix ecosystem. If you're already using Home Manager, Stowix provides a lighter-weight solution specifically for the readonly config problem.

## Contributing

This project is in early development. Contributions, ideas, and feedback are welcome! Please open an issue to discuss major changes before submitting a PR.

## License

*(To be determined)*

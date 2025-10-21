# Stowix Implementation Roadmap

This document tracks the implementation progress for Stowix. Tasks are organized by phase, with checkboxes to track completion.

## Phase 1: Project Setup

### Infrastructure
- [ ] Create basic `flake.nix` with project structure
- [ ] Set up development shell with necessary tools (Nix, Rust/Python/Go - TBD)
- [ ] Initialize git repository and add `.gitignore`
- [ ] Choose implementation language (considerations: Nix integration, performance, maintainability)
- [ ] Set up basic project directory structure
  - [ ] `src/` - Source code
  - [ ] `modules/` - Home Manager modules
  - [ ] `tests/` - Test suite
  - [ ] `docs/` - User documentation

### Design Decisions
- [ ] Define metadata storage format (track which files are cloned and where)
  - Options: JSON file in `~/.local/share/stowix/`, SQLite database, or Nix-based state
- [ ] Design clone location strategy
  - Option 1: Clone to `~/.local/share/stowix/clones/` and symlink to original location
  - Option 2: Copy directly to original location with backup of symlink
- [ ] Determine how to track the original Nix store path for each clone

## Phase 2: Core Functionality

### Clone Mechanism
- [ ] Implement file clone creation
  - [ ] Copy file from Nix store to writable location
  - [ ] Store metadata (original path, clone path, store path)
  - [ ] Handle symlink replacement safely
- [ ] Implement clone deletion/cleanup
- [ ] Handle edge cases:
  - [ ] File already exists at target location (not a symlink)
  - [ ] File permissions and ownership
  - [ ] Nested configuration directories

### State Management
- [ ] Create state directory structure (`~/.local/share/stowix/`)
- [ ] Implement metadata read/write operations
- [ ] Track clone-to-store mappings
- [ ] Implement state migration/upgrade path

### File Operations
- [ ] Implement safe file copy (preserve permissions, timestamps)
- [ ] Implement atomic file operations (prevent partial updates)
- [ ] Add validation (verify source is in /nix/store)

## Phase 3: CLI Implementation

### Basic CLI Structure
- [ ] Set up argument parsing (clap for Rust, argparse for Python, etc.)
- [ ] Implement help text and documentation
- [ ] Add version information
- [ ] Set up error handling and user-friendly error messages

### `stowix diff` Command
- [ ] Implement diff for single file
  - [ ] Read clone and store file
  - [ ] Generate unified diff
  - [ ] Colorize output
- [ ] Implement diff for all cloned files
- [ ] Add diff options:
  - [ ] `--quiet` - only show which files have changes
  - [ ] `--context N` - number of context lines
  - [ ] Handle binary files gracefully

### `stowix reset` Command
- [ ] Implement reset for single file
  - [ ] Prompt for confirmation (unless `--force`)
  - [ ] Copy store file to clone location
- [ ] Implement reset for all files (`--all`)
- [ ] Add safety checks:
  - [ ] Show diff before resetting
  - [ ] Require confirmation for destructive operations

### `stowix status` Command
- [ ] List all cloned files
- [ ] Show which files have been modified
- [ ] Show statistics (total clones, modified, unmodified)

### `stowix sync` Command (Advanced)
- [ ] Interactive helper to update Home Manager config
- [ ] Show diff and prompt for each changed file
- [ ] Generate Nix config snippets based on changes

## Phase 4: Home Manager Integration

### Nix Module System
- [ ] Create `modules/default.nix` - main module entry point
- [ ] Implement `stowix.enable` option
- [ ] Implement `stowix.clones` option (list of files to clone)
- [ ] Add activation script to create clones during home-manager switch

### Per-File Clone Options
- [ ] Extend `home.file.<name>` with `clone` option
- [ ] Extend `xdg.configFile.<name>` with `clone` option
- [ ] Implement module option processing
- [ ] Generate clone metadata from module configuration

### Auto-Clone Feature
- [ ] Implement `stowix.autoClone` option
- [ ] Discover all Home Manager managed files
- [ ] Create clones for discovered files
- [ ] Add whitelist/blacklist patterns

### Integration Testing
- [ ] Test with real Home Manager configurations
- [ ] Verify activation scripts work correctly
- [ ] Test multiple home-manager switch cycles
- [ ] Test with various file types (config files, scripts, etc.)

## Phase 5: Testing & Documentation

### Test Suite
- [ ] Unit tests for core functionality
  - [ ] File cloning operations
  - [ ] Metadata management
  - [ ] Diff generation
- [ ] Integration tests
  - [ ] Full CLI workflow tests
  - [ ] Home Manager module tests
  - [ ] Multi-file operations
- [ ] Edge case tests
  - [ ] Missing files
  - [ ] Permission errors
  - [ ] Concurrent modifications
  - [ ] Large files

### Documentation
- [ ] Write user guide
  - [ ] Installation instructions
  - [ ] Basic usage tutorial
  - [ ] Common workflows
  - [ ] Troubleshooting guide
- [ ] Create examples directory
  - [ ] Simple flake example
  - [ ] Advanced configuration examples
- [ ] Write API/architecture documentation for contributors
- [ ] Add inline code documentation

### CI/CD
- [ ] Set up GitHub Actions (or similar)
- [ ] Run tests on multiple Nix versions
- [ ] Check flake validity
- [ ] Run linters and formatters

## Phase 6: Polish & Release

### Error Handling & UX
- [ ] Comprehensive error messages with suggested fixes
- [ ] Handle all failure modes gracefully
- [ ] Add progress indicators for long operations
- [ ] Improve CLI output formatting

### Performance
- [ ] Optimize diff generation for large files
- [ ] Batch operations where possible
- [ ] Add caching for repeated operations

### Security & Safety
- [ ] Validate all file paths (prevent directory traversal)
- [ ] Add file size limits for cloning
- [ ] Secure metadata storage (proper permissions)
- [ ] Audit for potential security issues

### Release Preparation
- [ ] Choose and apply open source license (MIT, Apache 2.0, or GPLv3)
- [ ] Write CHANGELOG.md
- [ ] Create release process documentation
- [ ] Tag v0.1.0 release
- [ ] Publish to GitHub
- [ ] Announce in NixOS community channels

### Future Enhancements (Post-v1.0)
- [ ] Support for templates/file generation
- [ ] Integration with home-manager generations (per-generation clones)
- [ ] GUI or TUI interface
- [ ] Cloud sync of modifications
- [ ] Smart merge on home-manager switch (attempt to preserve user changes)
- [ ] Submit PR to Home Manager upstream

## Current Focus

**Next Steps:**
1. Complete Phase 1 - Project Setup
2. Make initial language choice and create basic project structure
3. Implement core clone mechanism (Phase 2)

**Blocked/Decisions Needed:**
- Language choice: Rust (performance, type safety) vs Bash (simplicity, Nix integration) vs Nix (tight integration)
- Clone location strategy (see Phase 1 design decisions)

---

*Last Updated: 2025-10-20*

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- Use the v13-native scene control `onChange` callback for the Token toolbar button instead of relying on deprecated `onClick` behavior.
- Support both array-based and object-based Token scene control collections when inserting the toolbar button on newer Foundry versions.
- Show a visible warning when no PCs are configured and no NPC tokens are selected, instead of silently doing nothing.
- Await initiative execution from the toolbar button and surface failures via notification/console logging instead of failing silently.
- Use the v13 namespaced APIs (`foundry.documents.Actor`, `foundry.documents.Combat`, `foundry.applications.apps.FilePicker`, `foundry.audio.AudioHelper`) when present, falling back to the old globals, so v13 no longer logs deprecation warnings.

### Changed
- `module.json` lists Foundry 13.351 as verified. This is the code that has been running on Foundry 13.351 since March 2026.
- Log prefix and notification text use plain ASCII.

## [1.0.0] - 2025-08-30

### Added
- **Initial public release** of Roll Initiative 5e
- **GM Toolbar Button**: Adds a d20 icon button to Token controls for one-click combat setup
- **Combat Management**: Automatically creates/activates combat on the current scene
- **PC Integration**: Adds configured PCs (by UUID) present on the scene to combat
- **NPC Integration**: Adds selected NPC tokens to combat automatically
- **Initiative Rolling**: Automatically rolls initiative for NPCs that don't have it yet
- **Flair Animation System**: Shows random artwork from 75+ AI-generated pieces when combat starts
- **Sound Effect System**: Optional audio accompaniment for combat initiation
- **Configuration System**: World-level settings for PC UUIDs, asset paths, and feature toggles
- **Animation Test Mode**: Client-side setting to preview all flair animations
- **Asset Management**: Support for custom PNG/WebP images and MP3/WAV audio files

### Technical Features
- **Foundry VTT Compatibility**: Core v11+ (verified on v11)
- **System Support**: D&D 5e (dnd5e) system integration
- **Socket Support**: Real-time communication for multi-user environments
- **Performance Optimized**: Lightweight implementation with minimal performance impact
- **No Dependencies**: Works out of the box without additional modules

### Artwork & Assets
- **75+ AI-Generated Artworks**: Fantasy-themed initiative and combat artwork
- **Multiple Art Styles**: Various artistic interpretations from medieval to modern fantasy
- **Audio Support**: Built-in sound effects for immersive experience
- **Customizable Assets**: Support for user-provided images and sounds

### Documentation
- **Comprehensive README**: Installation, usage, and configuration instructions
- **Settings Guide**: Detailed explanation of all module settings
- **Artwork Gallery**: Visual showcase of included assets
- **License Information**: MIT license for open use and modification



# CLAUDE.md - AI Assistant Development Guide for ReaKontrol

**Last Updated**: 2026-01-19
**Version**: 1.0

## Table of Contents
1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Build System](#build-system)
4. [Code Conventions](#code-conventions)
5. [Development Workflows](#development-workflows)
6. [Architecture & Design Patterns](#architecture--design-patterns)
7. [Platform-Specific Considerations](#platform-specific-considerations)
8. [Testing & Debugging](#testing--debugging)
9. [Common Tasks](#common-tasks)
10. [Important Notes for AI Assistants](#important-notes-for-ai-assistants)

---

## Project Overview

**ReaKontrol** is a cross-platform Reaper DAW control surface plugin that enables hardware control of Reaper's mixer, transport, and track operations through Native Instruments Komplete Kontrol keyboards (S-series Mk2, A-series, M-series).

### Key Information
- **Language**: C++11
- **License**: GNU General Public License v2.0
- **Original Author**: James Teh (https://github.com/jcsteh/reaKontrol)
- **Fork Maintainer**: brumbear@pacificpeaks (Pacific Peaks Studio)
- **macOS Contributions**: Björn Kalkbrenner (https://github.com/terminar)
- **Plugin Type**: Reaper control surface (shared library/DLL)
- **Supported Platforms**: Windows (x86/x64), macOS
- **Primary Dependencies**: Reaper SDK, WDL (WildCatDSP Library)

### What This Plugin Does
- Implements the NiMidi protocol to communicate with Komplete Kontrol keyboards via MIDI
- Provides 8-track bank mixer control (volume, pan, mute, solo, record-arm)
- Transport control (play, pause, record, stop, loop)
- Track navigation and selection
- Extended Edit Mode for tempo, loop, and custom action triggers
- Hot-plugging support for keyboard detection
- Configuration file support for custom actions

---

## Repository Structure

```
/home/user/reaKontrol/
├── src/                           # Source code directory
│   ├── main.cpp                   # Plugin entry point (120 lines)
│   ├── niMidi.cpp                 # Core NiMidi implementation (1,936 lines)
│   ├── reaKontrol.h               # Main header with API declarations (99 lines)
│   ├── swell-compat.cpp           # SWELL compatibility shim (1 line)
│   └── CMakeLists.txt             # Source build configuration
├── include/                       # Header files
│   └── reaper/                    # Reaper SDK headers
│       ├── reaper_plugin.h        # Reaper plugin API
│       ├── reaper_plugin_functions.h
│       └── WDL/
│           └── db2val.h           # Decibel conversion utility
├── build/                         # Build output directory (gitignored)
├── CMakeLists.txt                 # Root CMake configuration
├── readme.md                      # User documentation
├── .gitignore                     # Git ignore rules
├── .gitattributes                 # Git attributes
└── ReaKontrol_v100.png            # Plugin screenshot

Generated during build:
├── WDL/                           # Fetched by CMake (macOS only, gitignored)
└── build/
    ├── bin/                       # Runtime output (Windows)
    ├── lib/                       # Library output (macOS)
    └── CMakeCache.txt, etc.       # CMake generated files
```

### Key Files

#### src/main.cpp
- **Purpose**: Reaper plugin entry point
- **Exports**: `REAPER_PLUGIN_ENTRYPOINT()` function
- **Responsibilities**:
  - Initializes NiMidiSurface on plugin load
  - Registers control surface with Reaper
  - Handles plugin unload and cleanup
  - Provides cross-platform GetTickCount() implementation

#### src/reaKontrol.h
- **Purpose**: Main header with declarations
- **Contains**:
  - Reaper API function selection (REAPERAPI_WANT_* macros)
  - `BaseSurface` abstract base class
  - `getKkInstanceName()` helper declaration
  - Factory function: `createNiMidiSurface()`

#### src/niMidi.cpp
- **Purpose**: Core NiMidi protocol implementation
- **Size**: 1,936 lines (largest file)
- **Contains**:
  - NiMidi protocol constants (50+ command codes)
  - `NiMidiSurface` class implementing `IReaperControlSurface`
  - MIDI event handlers (50+ private methods)
  - State management (track focus, solo/mute caching)
  - Configuration file loading
  - Extended Edit Mode logic

#### src/swell-compat.cpp
- **Purpose**: Minimal SWELL compatibility shim
- **Platform**: macOS only
- **Contains**: Single extern declaration to avoid linking full WDL/swell

---

## Build System

### CMake Configuration

**Minimum Version**: 3.13.3
**C++ Standard**: C++11 (enforced via `CMAKE_CXX_STANDARD`)

### Build Commands

#### Windows (Visual Studio 2017)
```bash
cd build
cmake .. -A x64              # For 64-bit (or -A x86 for 32-bit)
cmake --build . --config Release
cmake --build . --target install  # Optional: copies to Reaper plugin dir
```

#### macOS (Xcode Command Line Tools)
```bash
cd build
cmake ..
cmake --build . --config Release
cmake --build . --target install  # Optional: copies to Reaper plugin dir
```

### Build Output

**Output Directories**:
- **Windows**: `build/bin/Release/reaper_kontrol.dll`
- **macOS**: `build/lib/reaper_kontrol.so`

**Install Targets**:
- **Windows**: `%APPDATA%/Reaper/UserPlugins/reaper_kontrol.dll`
- **macOS**: `$HOME/Library/Application Support/Reaper/UserPlugins/reaper_kontrol.so`

### Platform-Specific Dependencies

**Windows**:
- Visual Studio 2017 Community (2019 not yet supported)
- WinMM library (MIDI)
- SetupAPI library (USB device enumeration)

**macOS**:
- Command Line Tools for Xcode
- CoreFoundation framework
- readline library
- WDL (fetched via CMake FetchContent from https://github.com/justinfrankel/WDL.git)

### Debug vs. Release Builds

**Debug Mode** (`CMAKE_BUILD_TYPE=DEBUG`):
- Compiler flags: `-g -O0`
- Diagnostic macros enabled:
  - `CALLBACK_DIAGNOSTICS`
  - `CONNECTION_DIAGNOSTICS`
  - `DEBUG_DIAGNOSTICS`
  - `BASIC_DIAGNOSTICS`

**Release Mode** (default):
- Compiler flags: `-DRELEASEVERSION`
- No diagnostic output

---

## Code Conventions

### Naming Conventions

1. **Classes**: PascalCase
   - Examples: `BaseSurface`, `NiMidiSurface`

2. **Member Variables**: Underscore prefix
   - Examples: `_midiIn`, `_midiOut`, `_protocolVersion`, `_bankStart`

3. **Private Methods**: Underscore prefix
   - Examples: `_onMidiEvent()`, `_sendSysex()`, `_peakMixerUpdate()`

4. **Global Variables**: `g_` prefix
   - Examples: `g_trackInFocus`, `g_anySolo`, `g_extEditMode`, `g_actionList`

5. **Constants**: UPPER_SNAKE_CASE
   - Examples: `MIDI_CC`, `CMD_HELLO`, `BANK_NUM_TRACKS`, `KK_DEVICE_NAME`

6. **Functions**: camelCase
   - Examples: `getKkInstanceName()`, `loadActionList()`, `volToChar_KkMk2()`

### File Structure Conventions

#### Copyright Headers
Every source file must begin with:
```cpp
/*
 * ReaKontrol
 * [File description]
 * Author: brumbear@pacificpeaks
 * Copyright 2019-2020 Pacific Peaks Studio
 * Previous Authors: James Teh <jamie@jantrid.net>, Leonard de Ruijter, brumbear@pacificpeaks, Copyright 2018-2019 James Teh
 * License: GNU General Public License version 2.0
 */
```

#### Header Guards
Use `#pragma once` (not traditional include guards):
```cpp
#pragma once
```

### Platform-Specific Code

**Conditional Compilation**:
```cpp
#ifdef _WIN32
    // Windows-specific code
#endif

#ifdef __APPLE__
    // macOS-specific code
#endif
```

**Platform-Specific String Functions**:
```cpp
#ifdef __APPLE__
    #define strcpy_s(dest,dest_sz, src) strlcpy(dest,src, dest_sz)
#endif
```

### Code Style

1. **Indentation**: Tabs (consistent with existing code)
2. **Braces**: K&R style (opening brace on same line)
3. **Spacing**: Space after control keywords (`if`, `for`, `while`)
4. **Comments**:
   - `//` for single-line comments
   - `/* */` for multi-line comments
   - `// ToDo:` for action items

### Reaper API Usage

**Selective API Loading Pattern**:
```cpp
#define REAPERAPI_MINIMAL
#define REAPERAPI_WANT_GetNumMIDIInputs
#define REAPERAPI_WANT_GetNumMIDIOutputs
// ... only include needed functions
```

This minimizes plugin footprint and explicitly documents API dependencies.

### State Management

**Global State Variables** (defined in niMidi.cpp:103-139):
- Used for caching track state to optimize MIDI traffic
- Prefixed with `g_` for clarity
- Consider refactoring into class members (see ToDo at niMidi.cpp:104)

**Example**:
```cpp
static int g_trackInFocus = -1;
static bool g_anySolo = false;
static int g_soloStateBank[BANK_NUM_TRACKS] = { 0 };
static bool g_muteStateBank[BANK_NUM_TRACKS] = { false };
```

---

## Development Workflows

### Adding New Features

1. **Read existing code first**: Always examine related files before making changes
2. **Follow platform conventions**: Check for platform-specific requirements
3. **Update both platforms**: Ensure changes work on Windows and macOS
4. **Test on hardware**: Changes should be tested with a Komplete Kontrol keyboard if possible
5. **Maintain state caching**: Update cache variables when adding new state tracking
6. **Document MIDI protocol**: Add comments for new command codes

### Modifying MIDI Protocol

**Command Codes** (niMidi.cpp:29-86):
- All MIDI commands are defined as constants
- Format: `CMD_<NAME>` (e.g., `CMD_PLAY`, `CMD_TRACK_MUTED`)
- Add new commands in logical groupings
- Document protocol version if changes affect compatibility

**Example**:
```cpp
const unsigned char CMD_NEW_FEATURE = 0x70;  // Description of command
```

### Adding Custom Actions

**Configuration File**: Located at platform-specific paths
- **Windows**: `%APPDATA%\Reaper\UserPlugins\ReaKontrolConfig\reakontrol.ini`
- **macOS**: `~/Library/Application Support/Reaper/UserPlugins/ReaKontrolConfig/reakontrol.ini`

**Format**:
```ini
[reakontrol_actions]
action_0_ID=_SOME_ACTION_ID
action_0_name=Action Display Name
action_1_ID=_ANOTHER_ACTION
action_1_name=Another Action
; ... up to action_7_ID/name
```

**Loading**: See `loadActionList()` function (niMidi.cpp:154-212)

### Git Workflow

**Active Branch**: Check current development branch (typically `master` or feature branches)

**Commit Messages**:
- Follow project style: concise, descriptive
- Reference issue numbers if applicable
- Use present tense ("Add feature" not "Added feature")

**Example Git Commands**:
```bash
git status
git add src/niMidi.cpp
git commit -m "Add support for new MIDI command"
git push origin <branch-name>
```

---

## Architecture & Design Patterns

### Class Hierarchy

```
IReaperControlSurface (Reaper SDK interface)
    ↑
BaseSurface (abstract base, manages MIDI I/O)
    ↑
NiMidiSurface (concrete implementation, NiMidi protocol)
```

### BaseSurface Class

**Purpose**: Abstract base for control surface implementations
**Location**: src/reaKontrol.h:83-96

**Key Members**:
- `midi_Input* _midiIn`: MIDI input device
- `midi_Output* _midiOut`: MIDI output device

**Key Methods**:
- `Run()`: Called periodically by Reaper, processes MIDI events
- `_onMidiEvent()`: Pure virtual, implemented by subclasses

### NiMidiSurface Class

**Purpose**: Implements NiMidi protocol for Komplete Kontrol keyboards
**Location**: src/niMidi.cpp

**Virtual Methods** (from IReaperControlSurface):
- `GetTypeString()`, `GetDescString()`: Plugin identification
- `Run()`: Main loop (scans for keyboard, processes MIDI)
- `SetPlayState()`, `SetRepeatState()`: Transport callbacks
- `SetSurfaceVolume()`, `SetSurfacePan()`: Mixer callbacks
- `SetSurfaceMute()`, `SetSurfaceSolo()`, `SetSurfaceRecArm()`: Track state callbacks
- `Extended()`: Extended command handling (e.g., metronome)

**Private Methods** (50+ methods):
- Event handlers: `_onMidiEvent()`, `_onTrackSelect()`, `_onKnobVolumeChange()`
- State updates: `_peakMixerUpdate()`, `_allMixerUpdate()`, `_metronomeUpdate()`
- MIDI communication: `_sendCc()`, `_sendSysex()`
- Extended Edit Mode: `_showActionList()`, `_callAction()`, `_showTempoInMixer()`

### MIDI Communication Pattern

**SysEx Format**:
```
[Header: 10 bytes] [Command: 1 byte] [Value: 1 byte] [Track: 1 byte] [Info: variable] [End: 0xF7]
```

**Control Change (CC)**:
- Channel 15 (0xBF)
- Used for transport, navigation, knob changes, button states

**Connection Handshake**:
1. Scan for MIDI device (every 3 seconds if not connected)
2. Send `CMD_HELLO` with protocol version
3. Receive acknowledgment (transition to `KK_NIHIA_CONNECTED` state)
4. Begin normal operation

### State Management Pattern

**Caching Strategy**:
- Solo/mute states cached in arrays to reduce redundant MIDI messages
- Track focus cached to optimize bank navigation
- Only send MIDI updates when state actually changes

**Example** (niMidi.cpp:103-112):
```cpp
static int g_trackInFocus = -1;
static bool g_anySolo = false;
static int g_soloStateBank[BANK_NUM_TRACKS] = { 0 };
static bool g_muteStateBank[BANK_NUM_TRACKS] = { false };
```

---

## Platform-Specific Considerations

### Windows-Specific

**Headers**:
```cpp
#include <windows.h>
#include <SetupAPI.h>
#include <initguid.h>
#include <Usbiodef.h>
```

**Libraries**: `winmm`, `SetupAPI`

**MIDI Device Names**:
- S-series: `"Komplete Kontrol DAW - 1"`
- A-series: `"Komplete Kontrol A DAW"`
- M-series: `"Komplete Kontrol M DAW"`

**File Paths**: Backslashes (`\`)
```cpp
#define REAKONTROL_INI "\\UserPlugins\\ReaKontrolConfig\\reakontrol.ini"
```

**String Functions**: `strcpy_s()` available natively

### macOS-Specific

**Headers**:
```cpp
#include <sys/types.h>
#include <sys/time.h>
```

**Frameworks**: CoreFoundation, readline

**MIDI Device Names**:
- S-series: `"Bome Software GmbH & Co. KG - Komplete Kontrol DAW - 1"` (virtual MIDI port)
- A-series: `"Komplete Kontrol A DAW"`
- M-series: `"Komplete Kontrol M DAW"`

**File Paths**: Forward slashes (`/`)
```cpp
#define REAKONTROL_INI "/UserPlugins/ReaKontrolConfig/reakontrol.ini"
```

**String Functions**: Map `strcpy_s()` to `strlcpy()`
```cpp
#define strcpy_s(dest,dest_sz, src) strlcpy(dest,src, dest_sz)
```

**WDL Integration**:
- Fetched via CMake FetchContent
- Includes `swell-ini.cpp` for `GetPrivateProfileString()`
- Requires `swell-compat.cpp` shim

**Critical Compatibility Note** (PR #50):
- `strcpy_s()` not available on macOS
- Must use `strlcpy()` instead (niMidi.cpp:142)

---

## Testing & Debugging

### Diagnostic Flags

Enable in debug builds or manually define:

```cpp
#define CALLBACK_DIAGNOSTICS        // Logs Reaper callback invocations
#define CONNECTION_DIAGNOSTICS      // Logs keyboard connection attempts
#define DEBUG_DIAGNOSTICS           // Detailed MIDI event logging
#define BASIC_DIAGNOSTICS           // Basic operational diagnostics
```

**Auto-enabled** in CMake debug builds (src/CMakeLists.txt:55)

### Debug Output

**Reaper Console**:
Use `ShowConsoleMsg()` for debug output:
```cpp
#ifdef DEBUG_DIAGNOSTICS
    ostringstream s;
    s << "Debug info: " << value << "\n";
    ShowConsoleMsg(s.str().c_str());
#endif
```

### Testing Hardware Connectivity

**Connection States** (niMidi.cpp:121-125):
```cpp
KK_NOT_CONNECTED     // Scanning for device
KK_MIDI_FOUND        // Device found, attempting connection
KK_NIHIA_CONNECTED   // Fully connected and operational
```

**Hot-Plugging**:
- Scan interval: 3 seconds (`SCAN_T = 90`, divided by 30)
- Connection attempts: 2 (`CONNECT_N = 2`)

### Common Issues

1. **Build fails on macOS with strcpy_s error**:
   - Ensure `strcpy_s` macro is defined (niMidi.cpp:142)
   - Check WDL is properly fetched

2. **Plugin not appearing in Reaper**:
   - Verify install path matches Reaper's UserPlugins directory
   - Check plugin binary architecture matches Reaper (x86 vs x64)
   - Review Reaper console for load errors

3. **Keyboard not connecting**:
   - Enable `CONNECTION_DIAGNOSTICS` to see scan attempts
   - Verify MIDI device name matches platform constants
   - Check MIDI device is not in use by other software

---

## Common Tasks

### Adding a New MIDI Command

1. **Define command constant** (niMidi.cpp):
```cpp
const unsigned char CMD_NEW_FEATURE = 0x70;
```

2. **Handle in event dispatcher** (_onMidiEvent method):
```cpp
case CMD_NEW_FEATURE:
    _onNewFeature(evt->midi_message[2]);  // Value parameter
    break;
```

3. **Implement handler method**:
```cpp
void NiMidiSurface::_onNewFeature(unsigned char value) {
    // Implementation
}
```

4. **Update keyboard state** (if needed):
```cpp
_sendCc(CMD_NEW_FEATURE, newState);
```

### Adding a Track State Callback

1. **Override virtual method** from `IReaperControlSurface`:
```cpp
virtual void SetSurfaceNewState(MediaTrack* trackid, bool newState) override {
    // Cache old state
    // Update Reaper
    // Send MIDI update
}
```

2. **Update bank state cache**:
```cpp
static bool g_newStateBank[BANK_NUM_TRACKS] = { false };
```

3. **Send MIDI update**:
```cpp
_sendCc(CMD_TRACK_NEW_STATE, newState ? 1 : 0);
```

### Modifying Extended Edit Mode

**States** (niMidi.cpp:114-119):
```cpp
EXT_EDIT_OFF      // Normal mode
EXT_EDIT_ON       // Extended Edit active
EXT_EDIT_LOOP     // Loop editing
EXT_EDIT_TEMPO    // Tempo editing
EXT_EDIT_ACTIONS  // Custom actions
```

**Entry Point**: `_onMidiEvent()` handling `CMD_STOP_CLIP` (enters Extended Edit)

**Update Display**: `_extEditButtonUpdate()` method

### Changing Build Configuration

**Add New Source File**:
```cmake
# In src/CMakeLists.txt
set(reakontrol_SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/main.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/nimidi.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/new_file.cpp  # Add here
)
```

**Add Platform-Specific Library**:
```cmake
if(WIN32)
    set(reakontrol_LIBS
        winmm
        SetupAPI
        new_library  # Add here
    )
endif()
```

---

## Important Notes for AI Assistants

### When Analyzing This Codebase

1. **Read before modifying**: Always read the full context of files before suggesting changes
2. **Check both platforms**: Consider Windows and macOS implications for all changes
3. **Respect the license**: All modifications must remain GPL v2.0 compatible
4. **Follow existing patterns**: Match the coding style and conventions already in place
5. **Test protocol changes carefully**: MIDI protocol modifications affect hardware communication

### Critical Files to Understand

1. **niMidi.cpp**: Core logic, 1,936 lines, most complex file
2. **reaKontrol.h**: Interface definitions, essential for understanding architecture
3. **CMakeLists.txt**: Build system, crucial for platform compatibility
4. **readme.md**: User-facing documentation, keep in sync with code changes

### Code Quality Considerations

1. **ToDo comments**: Several exist in the codebase (e.g., niMidi.cpp:104, reaKontrol.h:16)
   - Consider addressing these when relevant to current task
   - Check if global variables should be class members

2. **Platform abstraction**: Consider whether platform-specific code could be better abstracted

3. **Magic numbers**: Some timing values use inline calculations (e.g., `FLASH_T = 16` divided by 30)
   - Consider adding explanatory comments when modifying

### When Suggesting Changes

1. **Preserve backward compatibility**: Configuration files, MIDI protocol
2. **Update both build systems**: Ensure Windows and macOS builds both work
3. **Maintain minimal API surface**: Only add Reaper API functions when necessary
4. **Consider MIDI bandwidth**: Optimize state updates to reduce traffic
5. **Document protocol versions**: If changing MIDI communication

### Testing Recommendations

**Minimum Testing**:
1. Build on target platform (Windows x64/x86 or macOS)
2. Load plugin in Reaper
3. Verify plugin appears in control surface preferences
4. Test basic transport controls
5. Test mixer bank navigation
6. Verify hot-plugging works

**Full Testing** (with hardware):
1. Connect Komplete Kontrol keyboard
2. Test all transport functions
3. Test mixer controls (volume, pan, mute, solo, arm)
4. Test Extended Edit Mode (LOOP, TEMPO, ACTIONS)
5. Test custom actions from ini file
6. Test hot-unplugging and reconnection

### File Size Awareness

**Large File Warning**: niMidi.cpp is 1,936 lines
- When reading, use offset/limit parameters if only need specific sections
- Consider refactoring opportunities for large methods
- Be mindful of context window when working with this file

### Recent Development History

**Version 1.00** (Latest):
- OSX support improvements (strcpy_s → strlcpy fix)
- Migration from SCons to CMake
- Configurable action buttons
- Extended Edit Mode features

**Active Development Areas**:
- Cross-platform compatibility
- Protocol version negotiation
- Custom action configuration
- Platform-specific MIDI device handling

---

## Quick Reference

### File Locations
- **Source**: `/home/user/reaKontrol/src/`
- **Headers**: `/home/user/reaKontrol/include/reaper/`
- **Build Output**: `/home/user/reaKontrol/build/`
- **Config (Win)**: `%APPDATA%\Reaper\UserPlugins\ReaKontrolConfig\reakontrol.ini`
- **Config (Mac)**: `~/Library/Application Support/Reaper/UserPlugins/ReaKontrolConfig/reakontrol.ini`

### Build Commands
```bash
# Configure
cd build && cmake .. [-A x64]  # Windows: specify architecture

# Build
cmake --build . --config Release

# Install (copies to Reaper plugin dir)
cmake --build . --target install
```

### Important Constants
- `BANK_NUM_TRACKS = 8`: Tracks per bank
- `MIDI_CC = 0xBF`: MIDI channel for CC messages
- `SCAN_T = 90`: Keyboard scan interval (3 seconds)
- Protocol version: Check `_protocolVersion` member

### Key Entry Points
- Plugin entry: `REAPER_PLUGIN_ENTRYPOINT()` in main.cpp:101
- Main loop: `NiMidiSurface::Run()` in niMidi.cpp
- MIDI handler: `NiMidiSurface::_onMidiEvent()` in niMidi.cpp

---

## Additional Resources

- **Original Repository**: https://github.com/jcsteh/reaKontrol
- **Fork Repository**: https://github.com/brummbrum/reaKontrol
- **Releases & Manual**: https://github.com/brummbrum/reaKontrol/releases
- **Reaper SDK**: https://www.reaper.fm/sdk/
- **WDL Library**: https://github.com/justinfrankel/WDL
- **CMake Documentation**: https://cmake.org/documentation/

---

**Document Maintenance**: Update this file when making significant architectural changes, adding new features, or modifying build processes. Keep the "Last Updated" date current.

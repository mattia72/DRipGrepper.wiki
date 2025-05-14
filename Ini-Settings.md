# DripGrepper / DRipExtensions.ini - Documentation

This file contains configuration parameters for the DRipGrepper application and its associated Delphi IDE extension. The file is divided into sections, each storing specific settings or histories.

---

## [RipGrepperSettings]
General configuration settings for DRipGrepper.

- **ExpertMode**: Enables expert mode (1 = enabled, 0 = disabled).
- **DebugTrace**: Sets the debug output level (e.g., `tftError`).
- **DebugTraceRegexFilter**: Regex filter for debug output.
- **ColorTheme**: Defines the color theme (empty = default).
- **EncodingItems**: List of available encodings (e.g., `none|utf8|windows-1252`).
- **CopyToClipBoardShell**: Copies shell commands to the clipboard (1 = enabled, 0 = disabled).
- **LoadLastSearchesOnStartup**: Loads the last search history on startup (1 = enabled, 0 = disabled).

---

## [DelphiExtensionSettings]
Settings for the Delphi IDE extension.

- **OpenWithShortCut**: Shortcut for "Open With..." (e.g., `Shift+Alt+O`).
- **IDEContext**: Context ID for the IDE (default: 3).
- **SearchSelectedShortCut**: Shortcut for search (e.g., `Shift+Alt+R`).

---

## [SearchPathsHistory]
Stores the most recently used search paths.

- **Item_X**: List of paths used for searches.

---

## [SearchTextsHistory]
Stores the most recently used search texts.

- **Item_X**: List of search texts (e.g., regex expressions or keywords).

---

## [FileMasksHistory]
Stores the most recently used file masks.

- **Item_X**: List of file masks (e.g., `*.pas;*.dfm;*.dpr`).

---

## [RipGrepperSearchSettings]
Settings for search parameters.

- **Encoding**: Default encoding for searches (e.g., `windows-1252`).
- **Pretty**: Enables "Pretty" output (1 = enabled, 0 = disabled).
- **Hidden**: Searches in hidden files (1 = enabled, 0 = disabled).
- **NoIgnore**: Ignores `.gitignore` files (1 = enabled, 0 = disabled).
- **Context**: Number of context lines for searches (e.g., `0`).

---

## [ColorSettings]
Defines colors for various UI elements.

- **SearchTextInHistory**: Color for search texts in history.
- **NormalText**: Default text color.
- **CounterText**: Color for counter texts.
- **StatisticsText**: Color for statistics.
- **ReplacedText**: Color for replaced text.
- **ErrorText**: Color for error messages.
- **LineNumText**: Color for line numbers.
- **ReplaceText**: Color for replacement texts.
- **FileText**: Color for file names.
- **MatchText**: Color for matched texts.
- **AlternateRow**: Color for alternating rows.

---

## [RipGrepSettings]
Settings for RipGrep integration.

- **SearchPath**: Default search path.
- **FileMasks**: Default file masks.
- **RgExePath**: Path to the `rg.exe` file.
- **SearchParams**: Additional search parameters.

---

## [NodeLookSettings]
Settings for the appearance of search results.

- **FilterMode**: Filter mode (e.g., `File`).
- **ExpandNodes**: Expand nodes by default (1 = enabled, 0 = disabled).
- **ShowFileIcon**: Show file icons (1 = enabled, 0 = disabled).
- **ShowRelativePath**: Show relative paths (1 = enabled, 0 = disabled).
- **AlternateRowColors**: Use alternating row colors (1 = enabled, 0 = disabled).
- **IndentLines**: Show indentation lines (1 = enabled, 0 = disabled).

---

## [ExpertOptionHistory]
Stores the most recently used expert options.

- **Item_X**: List of expert options (e.g., `--stats`).

---

## [ReplaceTextsHistory]
Stores the most recently used replacement texts.

- **Item_X**: List of replacement texts.

---

## [OpenWithSettings]
Configuration for the "Open With..." option.

- **Item_X**: Configuration for external programs.
  - **True/False**: Enables or disables the entry.
  - **Name**: Display name of the program.
  - **Command**: Command to open the file.
  - **Description**: Description of the entry.

---

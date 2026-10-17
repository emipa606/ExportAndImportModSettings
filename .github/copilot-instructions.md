# GitHub Copilot Instructions for RimWorld Mod: Export and Import Mod Settings

## Mod Overview and Purpose
The "Export and Import Mod Settings" mod was developed to simplify the process of managing mod-specific configurations within RimWorld, especially for users curating and sharing mod-packs. Instead of modifying each mod individually to allow exporting settings, this mod integrates with the game to provide a unified solution. It enables players to export their current mod settings to a specified location and import them back, transferring configurations easily between different setups.

### Mod Features
- **Export Current Mod Settings**: Users can export settings for any mod via the options menu, except for mods using HugsLib due to its unique settings management.
- **Import Mod Settings**: Overwrites existing settings with configurations from a file and reloads mods to apply changes.
- **Export/Import All Active Mods**: Offers functionality from the mod settings window to handle all active mods at once.
- **Customizable File Location**: Default export/import location is set to the desktop but can be adjusted in the mod's settings.

## Key Features and Systems
- **User Interface Integration**: Adds buttons to the mod-options menu for easy access to export/import functionalities.
- **Settings Management**: Automates the backup and restoration of mod configurations.
- **Error Handling**: Built-in mechanisms to address potential issues that arise from setting imports.

## Coding Patterns and Conventions
- **Namespace Usage**: Grouping related functionalities within appropriate namespaces for code clarity.
- **Class Structuring**: Each C# file contains one primary class relevant to a specific feature of the mod.
- **Method Naming**: Methods are clearly named to denote their functionality, enhancing readability (e.g., `GetDefaultSaveLocation`, `DoSettingsWindowContents`).

## XML Integration
Although this mod primarily utilizes C# for its logic, it doesn't directly include XML files. Integration with XML settings from other mods is handled via C# logic that reads and writes configurations in RimWorld's mod-settings XML format.

## Harmony Patching
- **Postfix Patch**: Applied within the `Dialog_ModSettings_DoWindowContents` class to augment the mod-options window. This allows for non-destructive modifications adding the export/import buttons while maintaining compatibility with other mods.

csharp
[HarmonyPatch(typeof(Dialog_ModSettings), "DoWindowContents")]
public static class Dialog_ModSettings_DoWindowContents
{
    // Adds functionality after the original method
    static void Postfix(Dialog_ModSettings __instance, Rect rect)
    {
        // Code to add export/import buttons
    }
}


## Suggestions for Copilot
To maximize the utility of GitHub Copilot within the context of this RimWorld mod, consider the following prompts and use cases:
- **UI Elements**: "Create a button for mod settings window that triggers export functionality."
- **File Handling**: "Generate code to compare two mod setting files for differences."
- **Localization**: "Add support for multi-language settings descriptions in the mod options."
- **Error Checking**: "Add error handling for file operations when exporting mod settings."
- **Performance Optimization**: "Suggest improvements for file I/O operations regarding large mod setting imports."

By following these guidelines, contributions to the mod can remain consistent, robust, and efficient, supporting an enhanced user experience for managing mod settings in RimWorld.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.


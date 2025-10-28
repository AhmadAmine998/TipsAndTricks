# TipsAndTricks
A collection of nifty tips and tricks I learn over time

# Table of Contents
- [Introduction](#introduction)
- [Tips and Tricks](#tips-and-tricks)
    - [VS Code](#vs-code)
    - [C/C++](#cc)
    - [Miscellaneous](#miscellaneous)
- [Contributing](#contributing)
- [License](#license)

# Introduction
This is a personal repository where I document various tips and tricks that I find useful in my daily work and projects. The goal is to have a centralized place to store these insights for future reference, for myself and others.

# Tips and Tricks
## VS Code
### 1. Multi-line Editing
To edit multiple lines at once in VS Code, you can hold down the `Alt` key (or `Option` on Mac) and click to place multiple cursors. This allows you to type or edit text in several places simultaneously. To go vertically up from one line to another, you can also use `Ctrl + Shift + Alt + Up/Down Arrow` (or `Option + Command + Up/Down Arrow` on Mac) on Windows.

### 2. Quick Pylance Linting for Large Imports
If you're working with large libraries in Python (i.e for me - [`vulkan`](https://pypi.org/project/vulkan/)), Pylance can take a long time to analyze your code even for very small edits. This is annoying and can break your workflow. To fix this, you can pre-compute the typings for the library using pyright and store them in a `.pyi` file. Here's how you can do it:

1. Install `pyright` if you haven't already:
   ```bash
   pip install pyright
   ```

2. Create a stub of the large library using `pyright`:
   ```bash
   pyright --createstub annoyingly_large_library
   ```

3. Edit your `settings.json` in VS Code to include the path to the generated `.pyi` file:
   ```json
   {
        "python.analysis.stubPath": "./path/to/generated/stubs",
        "python.analysis.exclude": [
            "**/site-packages/annoyingly_large_library/**"
        ]
   }
   ```
By doing this, you tell Pylance to use the pre-computed typings from the `.pyi` file instead of analyzing the actual library code every time. If your package is in your project, you may need to adjust the exclude path accordingly. Do note that this method works best for libraries that do not change frequently, as you'll need to regenerate the stubs if the library updates.

4. Done! Now Pylance should use the pre-computed typings from the `.pyi` file, significantly speeding up (near instantaneuous) linting and analysis for that library.

### 3. C/C++ Point to Function Implementation
In VS Code, if you want to quickly navigate to the implementation of a function in C/C++, you can use the "Go to Definition" feature which you can do quickly by holding left `Ctrl` and clicking on the function name. This works really well for Python, but for C/C++ it sometimes points to the declaration in the header file instead of the actual implementation in the source file. To resolve this, you can add the following setting to your `settings.json`:

```json
{
    // C/C++ extension indexing excludes (affect Go to Definition)
    "C_Cpp.files.exclude": {
        "**/build/**": true,
        "Some Folder I want to Ignore": true,
        "**/*.h": true,                   // works only if files are checked (see below)
    },

    // Exclusion policy: control whether files and/or folders are checked
    // Options depend on extension version; pick one that includes "files".
    // Common choices:
    // "checkFolders"                -> only folders
    // "checkFiles"                  -> only files
    // "checkFilesAndFolders"        -> both
    "C_Cpp.exclusionPolicy": "checkFilesAndFolders",
    "C_Cpp.default.compileCommands": "${workspaceFolder}/build/compile_commands.json"
}
```
Breakdown:
- The `C_Cpp.files.exclude` setting allows you to specify files or folders that the C/C++ extension should ignore during indexing. By excluding header files (`**/*.h`), you can help the extension focus on source files where implementations are located.
- The `C_Cpp.exclusionPolicy` setting determines whether the exclusion rules apply to files, folders, or both. By setting it to `checkFilesAndFolders`, you ensure that both files and folders specified in the exclusion list are considered.
- **HIGHLY RECOMMENDED** The `C_Cpp.default.compileCommands` setting points to the `compile_commands.json` file, which provides the extension with information about how your project is built. This can improve the accuracy of code navigation features like "Go to Definition".

## C/C++
### 1. CMake with Conda Environments
If you want to use CMake with a Conda environment, you can ensure this by invoking CMake from within the conda environment using the following command:

```bash
conda run -n your_env_name cmake ..
```

this is (in my opinion) much easier than having to fiddle around with setting environment variables manually.

## Miscellaneous
### 1. Contributing to Wikipedia
If you want to contribute to a Wikipedia article, but not sure how to start, use the following text snippet as a template for your edit summary:

```
Lorem ipsum dolor ''[[Potentially a Wikipedia Page in the Future]]'' on ipsum lorem ''[[Wikipedia Page|custom text]]'', more lorem ipsum <ref>YOUR CITATION HERE</ref>
```
Breakdown:
- Use double single quotes `''` to italicize text.
- Use double square brackets `[[...]]` to link to other Wikipedia pages. If the page doesn't exist yet, it will be created as a red link.
- Use `[[Page Name|custom text]]` to display custom text for a link. For example, `[[Python (programming language)|Python]]` will display as "Python". Note that you may need to name the articles exactly as they appear on Wikipedia for the links to work correctly. An easy fix is to use the Wikipedia search bar to find the exact article name.
- Use `<ref>...</ref>` tags to add citations for your information. To fill these in, use the citation tool provided by Wikipedia in the visual editor. Use this when your information does not come from existing references or wikipedia articles. ALWAYS CITE YOUR SOURCES!

# Contributing
Contributions are welcome! If you have a tip or trick that you'd like to share, feel free to open a pull request or issue.

# License
This repository is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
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
       "python.analysis.extraPaths": [
           "./path/to/generated/stubs"
       ]
   }
   ```

4. Done! Now Pylance should use the pre-computed typings from the `.pyi` file, significantly speeding up (near instantaneuous) linting and analysis for that library.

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
- Use `<ref>...</ref>` tags to add citations for your information. To fill these in, use the citation tool provided by Wikipedia in the visual editor.
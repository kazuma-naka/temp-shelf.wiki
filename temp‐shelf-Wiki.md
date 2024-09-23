# temp-shelf Wiki

Welcome to the **temp-shelf** wiki! This page will guide you through installation, usage, and contributing to the project.

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Usage](#usage)
4. [Features](#features)
5. [Contributing](#contributing)
6. [License](#license)

---

## Overview

`temp-shelf` is a lightweight Electron-based application designed for temporary file storage during drag-and-drop operations. It allows users to conveniently manage files without cluttering their system. `temp-shelf` simplifies file management by offering a temporary space to store files before they're moved or deleted.

---

## Installation

To install and use `temp-shelf`, follow these steps:

### Prerequisites

- Ensure that you have Node.js and npm installed on your system.

### Installing from npm

You can install `temp-shelf` directly from npm:

```bash
npm install temp-shelf
```

### Running the app

To run the application after installation, execute the following command:

```bash
npx temp-shelf
```

Alternatively, if you're running it locally:

```bash
npm run start
```

---

## Usage

### Drag and Drop Functionality

`temp-shelf` allows you to drag and drop files into a temporary area. These files will be stored until you're ready to move them elsewhere or discard them.

### Temporary Storage

Once files are dragged into the application, they will remain in the list until you either:
- Move them to a new location.
- Delete them from the temporary storage.

You can drag files out of the app to move them to another location on your system.

### Clearing Storage

To clear all files from the temporary shelf, simply click the 'Clear Shelf' button.

---

## Features

- **Drag-and-Drop Support**: Easily drag files into the app for temporary storage.
- **Temporary Storage**: Files remain in the app until you're ready to move or delete them.
- **Clear Shelf**: Remove all files from the temporary storage with a single click.
- **Cross-Platform**: Works on both Windows and Linux (targeted primarily for Ubuntu).

---

## Contributing

We welcome contributions from the community! If you would like to contribute to `temp-shelf`, follow these steps:

### Getting Started

1. Fork the repository on GitHub.
2. Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/your-username/temp-shelf.git
    ```
3. Make your changes and create a pull request.

### Guidelines

- Ensure your code follows the project's coding style.
- Write clear, concise commit messages.
- Make sure to add or update tests for any new features or bug fixes.

---

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/kazuma-naka/temp-shelf/blob/main/LICENSE) file for more details.
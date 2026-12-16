# Inventory Management System — JavaFX

An object-oriented desktop application developed during my computer science degree to simulate inventory management for a small manufacturing business.

## Features

- Manage parts and products through a graphical interface
- Add, modify and delete inventory records
- Model in-house and outsourced parts
- Associate parts with products
- Search and display inventory information

## Architecture

| Directory | Responsibility |
| --- | --- |
| `src/Main` | Application entry point |
| `src/Model` | Part, Product and Inventory classes |
| `src/ViewController` | JavaFX FXML views and controllers |

The project uses Java, JavaFX and an object-oriented model/view/controller organization. FXML defines the graphical screens, while controllers connect user interactions with inventory operations.

## Local development

The historical project used JDK 17, JavaFX 17.0.1 and IntelliJ IDEA on Windows. Open the original IntelliJ project, configure a compatible JDK and JavaFX SDK, and use the main application class under `src/Main` to launch it. The repository is not configured as a Maven or Gradle build; portability and full UI execution have not been independently verified during the portfolio update.

## Portfolio notes

This is an academic desktop prototype, not a production inventory system. The original project is preserved. The current README omits assessment directions; older supporting assets and repository history still require a separate privacy and rights review.

[My other software projects](https://github.com/Nrobi71).

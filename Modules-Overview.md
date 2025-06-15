# 🧱 Modules Overview

## Package Structure

```
com.algounix
├── data // DB connection and access layer
├── model // Java classes representing entities
├── ui // Swing UI components
├── report // JFreeChart-based reporting
└── util // Helper utilities
```


### Notable Classes

- `MySQL.java` – Handles DB connection.
- `Dashboard.java` – Main GUI window.
- `QRGenerator.java` – Dialog for QR code generation.
- `ReportPanel.java` – Visualizes data using charts.

The system follows MVC architecture for separation of concerns.

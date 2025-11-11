# ISO 11929 Assistant: A Comprehensive Tool for Nuclear Measurement Analysis

The ISO 11929 Assistant is a web and desktop application designed to make the ISO 11929 standard accessible and applicable for students, technicians, engineers, and researchers in the nuclear field. It simplifies the complex calculations of characteristic limits and provides powerful visualization and analysis tools.

### Key Features

*   **ISO 11929 Calculations**: Accurately computes decision threshold (y*), detection limit (y#), and best estimate confidence intervals.
*   **Multiple Analysis Modes**:
    *   **Standard**: For basic gross and background count measurements.
    *   **Spectrometry**: For ROI-based analysis, with background scaling.
    *   **Surface Control**: For calculations related to surface contamination checks, targeting activity per area (e.g., Bq/cm²).
    *   **Chamber/Tunnel**: For fixed measurement systems like portals with a set measurement time.
    *   **Laundry Control**: For conveyor-based systems where measurement time depends on speed and detector size.
*   **Interactive Visualization**: Dynamically generated charts display statistical distributions (H₀, H₁, and measurement) to provide a clear visual understanding of the results.
*   **Advanced Expert Mode**:
    *   **Monte Carlo Simulation**: A robust method for uncertainty propagation, ideal for low-count scenarios.
    *   **Correlation Coefficient**: Allows accounting for dependencies between background and calibration uncertainties.
*   **Advanced Spectrum Analyzer**: An innovative tool to **load a spectrum *image*** or **an ANSI N42.42 file**, perform an interactive energy calibration, and automatically detect and identify radionuclide peaks.
*   **High-Precision Gamma Library**: Peak identification is powered by a high-quality radionuclide library sourced from the **BIPM's "Table of Radionuclides"**, ensuring accurate and reliable results.
*   **Utility Tools**:
    *   **Decay Calculator**: Corrects calibration source activity over time.
    *   **Peak Identifier**: Quickly finds potential nuclides from a list of energies.
*   **Data Management**: Save and load complete measurement configurations as JSON files for reproducibility and sharing.
*   **Multilingual Support**: Fully available in English, French, German, and Spanish.

### Target Audience

*   **Students**: To learn and visualize the statistical concepts behind the standard.
*   **Technicians**: For rapid and reliable calculation of characteristic limits in daily operations.
*   **Engineers**: To design and validate measurement protocols and run advanced simulations.
*   **Researchers**: For a transparent and documented tool for data analysis and reporting.
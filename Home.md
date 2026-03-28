Home

  # SDM Telemetry Wiki

  SDM Telemetry is a custom Formula SAE telemetry stack built around:

  - Morse Micro HaLow AP/STA bridge nodes
  - an RP2350 CAN sniffer / UART bridge
  - a Python dashboard for live telemetry, logging, alerts, custom graphs, and stream inspection

  ## Main Components

  - `dashboard/can_dashboard_gui.py`
    - Main telemetry dashboard GUI
  - `firmware/rp2350_can_bridge_main.py`
    - RP2350 CAN bridge / decoder script
  - `scripts/`
    - Launchers for dashboard and monitors
  - `docs/`
    - setup and monitor instructions
  - `references/`
    - GUI references, hardware photos, and PCLink screenshots

  ## Quick Start

  Install dependencies:

  ```powershell
  py -3 -m pip install -r .\requirements.txt

  Run the dashboard in demo mode:

  py -3 .\dashboard\can_dashboard_gui.py --demo

  Run the dashboard on live data:

  py -3 .\dashboard\can_dashboard_gui.py --port COM12

  ## Wiki Pages

  - Setup (Setup)
  - Repository Structure (Repository-Structure)
  - Hardware Architecture (Hardware-Architecture)
  - Running The Dashboard (Running-The-Dashboard)
  - Monitors And Ports (Monitors-And-Ports)
  - CAN Streams And Decoding (CAN-Streams-And-Decoding)
  - Dashboard Features (Dashboard-Features)
  - Troubleshooting (Troubleshooting)


  **Setup**
  ```md
  # Setup

  ## Requirements

  - Python 3.10+
  - `pyserial`
  - `Pillow`
  - ESP-IDF if you want to use the AP/STA monitor scripts

  ## Install Python Dependencies

  ```powershell
  py -3 -m pip install -r .\requirements.txt

  If py is not available:

  python -m pip install -r .\requirements.txt

  ## ESP-IDF

  The AP/STA monitor scripts look for idf_monitor.py in:

  1. IDF_MONITOR_PY
  2. IDF_PATH\tools\idf_monitor.py
  3. a manually supplied -IdfPath

  Example:

  $env:IDF_PATH = 'C:\Espressif\frameworks\esp-idf-v5.1.1'

  ## First Test

  Run demo mode first:

  py -3 .\dashboard\can_dashboard_gui.py --demo

  Then move to live serial input:

  py -3 .\dashboard\can_dashboard_gui.py --port COM12


  **Repository Structure**
  ```md
  # Repository Structure

  ## Runtime Code

  - `dashboard/`
    - Dashboard GUI
  - `firmware/`
    - RP2350 bridge / decoder script

  ## Docs

  - `docs/CAN_BRIDGE_INSTRUCTIONS.md`
  - `docs/MONITORS.md`
  - `docs/SETUP.md`

  ## Assets

  - `assets/logos/`
    - Team logos used by the dashboard

  ## References

  - `references/gui/`
    - GUI reference images
  - `references/photos/`
    - Hardware/setup photos
  - `references/pclink/`
    - PCLink screenshots used to derive stream mappings

  ## Scripts

  - `scripts/open_dashboard.ps1`
  - `scripts/open_sta_monitor.ps1`
  - `scripts/open_ap_monitor.ps1`
  - `scripts/open_rp2350_monitor.ps1`

  Hardware Architecture

  # Hardware Architecture

  ## Data Path

  Vehicle CAN bus -> RP2350 -> UART -> HaLow AP board -> HaLow STA board -> Dashboard GUI

  ## Roles

  ### RP2350
  - Reads CAN traffic
  - Decodes selected frames
  - Sends translated serial lines over UART

  ### AP Board
  - Receives UART output from RP2350
  - Bridges data over Morse Micro HaLow

  ### STA Board
  - Connects to the AP board
  - Exposes the forwarded telemetry stream over serial to the PC

  ### Dashboard
  - Reads forwarded serial lines
  - Updates live gauges, tachometer, graphs, alerts, and settings UI

  ## Common Port Mapping

  - `COM12` = STA board
  - `COM13` = AP board
  - `COM15` = RP2350

  These may vary by machine.

  Running The Dashboard

  # Running The Dashboard

  ## Demo Mode

  Use this if you want to test the UI without hardware:

  ```powershell
  py -3 .\dashboard\can_dashboard_gui.py --demo

  ## Live Mode

  Use the STA serial port:

  py -3 .\dashboard\can_dashboard_gui.py --port COM12

  ## Launcher Script

  If the script works on your machine:

  powershell -ExecutionPolicy Bypass -File .\scripts\open_dashboard.ps1 -Port COM12

  ## Notes

  If the launcher script fails, use the direct Python command above. That is the most reliable fallback.


  **Monitors And Ports**
  ```md
  # Monitors And Ports

  ## Monitor Scripts

  STA:
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\open_sta_monitor.ps1 -Port COM12

  AP:

  powershell -ExecutionPolicy Bypass -File .\scripts\open_ap_monitor.ps1 -Port COM13

  RP2350:

  powershell -ExecutionPolicy Bypass -File .\scripts\open_rp2350_monitor.ps1 -Port COM15

  ## Typical Workflow

  1. Open the STA monitor
  2. Open the AP monitor if needed
  3. Open the RP2350 monitor if needed
  4. Open the dashboard on the STA port

  ## Notes

  - The AP/STA scripts expect the firmware ELFs to exist in the parent example repo build folders
  - Exit ESP-IDF monitor with Ctrl+]
  - Stop RP2350 monitor with Ctrl+C


  **CAN Streams And Decoding**
  ```md
  # CAN Streams And Decoding

  ## Current Working Mapping

  ### PDM
  - Channel 1
  - CAN ID `500`
  - `Link Razor PDM`

  ### User Stream 2
  - Channel 2
  - CAN ID `1000`

  ## Stream 2 / Frame 1

  - Engine Speed
  - ECT
  - Oil Temperature
  - Oil Pressure
  - Neutral/Park

  ## Stream 2 / Frame 2

  - Lambda 1
  - TPS (Main)
  - Gear (Status)
  - Driven Wheel Speed
  - Oil Pressure

  ## Stream 2 / Frame 3

  - APS (Main)
  - Fuel Pressure

  ## Notes

  - The GUI settings window mirrors the decode model for reference/configuration
  - The settings UI is not automatically the source of truth for the live decoder unless that is explicitly wired in later
  - PCLink screenshots in `references/pclink/` were used to derive the current stream mapping

  Dashboard Features

  # Dashboard Features

  ## Live Tab

  - Large engine speed tachometer
  - Live gauges for key metrics
  - Header status pill for live / stale / offline
  - Throughput indicator
  - Critical alert bar
  - Team branding / logo support

  ## Logging Tab

  - Default graph layout for:
    - RPM
    - TPS
    - Lambda
    - APS or related logging views

  ## Custom Graphs

  - Multiple metrics on one graph
  - Per-metric line colors
  - Per-metric y-axes
  - Right-click rename
  - Right-click edit metrics

  ## Settings

  - Mode tab
  - Streams tab
  - Critical tab

  ## Demo Mode

  - Simulates live values for UI testing
  - Useful for layout and feature development without hardware

  Troubleshooting

  # Troubleshooting

  ## Dashboard Does Not Start

  Make sure dependencies are installed:

  ```powershell
  py -3 -m pip install -r .\requirements.txt

  Run directly instead of the launcher:

  py -3 .\dashboard\can_dashboard_gui.py --demo

  ## Launcher Script Fails

  Use the direct Python command instead:

  py -3 .\dashboard\can_dashboard_gui.py --port COM12

  ## No Live Data

  Check:

  - STA board is connected
  - AP board is powered
  - RP2350 is powered and sniffing
  - correct COM port is being used

  ## RP2350 Is Sniffing But Dashboard Shows Offline

  That usually means:

  - COM12 is not receiving forwarded data
  - AP/STA bridge is not forwarding
  - another process already holds the serial port

  ## PySide / Qt / Python Errors

  If running an older alternate frontend:

  - make sure required packages are installed
  - prefer a clean virtual environment
  - verify Python version compatibility

  ## Monitor Scripts Cannot Find ESP-IDF

  Set one of:

  - IDF_MONITOR_PY
  - IDF_PATH

  Or pass -IdfPath to the AP/STA monitor scripts.


  **Development**
  ```md
  # Development

  ## Main File To Edit

  - `dashboard/can_dashboard_gui.py`

  ## Typical Changes

  - UI layout and styling
  - gauge behavior
  - custom graph behavior
  - settings UI
  - alert logic
  - demo mode behavior

  ## Run During Development

  Demo:

  ```powershell
  py -3 .\dashboard\can_dashboard_gui.py --demo

  Live:

  py -3 .\dashboard\can_dashboard_gui.py --port COM12

  ## Notes

  - The dashboard is plain Python source, so contributors can edit it directly
  - The GUI is open to customization if the repo license permits redistribution/modification
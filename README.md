# 🧠 Week 5 – OpenROAD: RTL-to-GDSII Flow

## 📘 Overview  
**OpenROAD** is an open-source, fully automated **RTL-to-GDSII** flow for **digital IC design**.  
It supports:
- Synthesis  
- Floorplanning  
- Placement  
- Clock Tree Synthesis (CTS)  
- Routing  
- Final layout generation  

OpenROAD enables **rapid design iterations**, making it ideal for **academic research** and **industry prototyping**.

---

## ⚙️ Steps to Install and Run OpenROAD

### **1️⃣ Clone the OpenROAD Repository**
```bash
git clone --recursive https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts
cd OpenROAD-flow-scripts
```
 2️⃣ Run the Setup Script
```
###sudo ./setup.sh
```
💡 This installs all required base and version-specific packages.

### 3️⃣ Build OpenROAD
```
./build_openroad.sh --local

```
⚙️ This compiles and builds OpenROAD locally on your system.
### 4️⃣ Verify Installation
```
source ./env.sh
yosys -help  
openroad -help
```
✅ If both commands show help messages, your installation is successful.
### 5️⃣ Run the OpenROAD Flow
```
cd flow
make
```
This executes the complete RTL-to-GDSII flow using the built-in example designs.
### 6️⃣ Launch the Graphical User Interface (GUI)
```
make gui_final
```
🖥️ Opens the GUI to visualize the final layout after routing and GDS generation.
--------------------------------------------------------------------------------------------------
### 🗂️ ORFS Directory Structure and File Formats
```
OpenROAD-flow-scripts/
├── docker/          → Docker-based installation scripts
├── docs/            → Documentation for OpenROAD and flow scripts
├── flow/            → Files related to RTL-to-GDS flow
│   ├── design/      → Example designs for different technology nodes
│   ├── makefile     → Automated flow control file
│   ├── platform/    → Tech libraries (LEF, GDS, LIB files)
│   ├── tutorials/   → Example tutorials and guides
│   ├── util/        → Utility scripts for automation
│   ├── scripts/     → Flow management and run scripts
├── jenkins/         → Regression test files for build verification
├── tools/           → Required tools for running the flow
├── etc/             → Dependency installers and helper scripts
├── setup_env.sh     → Environment setup script for flow execution
```
### 🎯 Outcome

- Successfully installed and executed OpenROAD on Ubuntu.

- Explored RTL-to-GDSII automation.

- Understood directory structure and flow organization.

- Visualized final chip layout in GUI.
  ### 🧰 Tools Used

- Ubuntu 20.04 / 22.04

- Yosys

- OpenROAD

- TritonRoute

- OpenSTA
  ### 🧑‍💻 Author

Laharika
VLSI Enthusiast | RTL-to-GDSII Learner | Open-Source EDA Explorer

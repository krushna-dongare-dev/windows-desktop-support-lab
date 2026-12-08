# Windows Device Driver Troubleshooting Lab

## Objective

To identify unknown hardware devices in Windows Device Manager, investigate their Hardware IDs, install available drivers, and verify successful driver installation.

## System Environment

- Operating System: Windows 10 64-bit
- Laptop: HP 15 Notebook PC
- Processor: Intel Core i5-4210U
- RAM: 12 GB

## Tools Used

- Windows Device Manager
- Hardware IDs
- Windows Update
- Optional Driver Updates

## Practical Steps

### 1. Inspect Device Manager

Opened Device Manager and inspected the hardware categories.

Identified several devices displaying yellow warning icons under the Other devices category.

### 2. Identify Unknown Devices

Opened each device's Properties and checked:

**Properties → Details → Hardware Ids**

Used the vendor and device identifiers to investigate the hardware.

Devices investigated:

- Intel SMBus Controller
- Intel Management Engine Interface
- Realtek PCIe Card Reader
- Ralink Bluetooth PCIe Adapter

### 3. Install Available Drivers

Navigated to:

**Settings → Update & Security → Windows Update → View optional updates → Driver updates**

Installed the available relevant driver updates.

### 4. Verify Installation

Restarted the laptop and reopened Device Manager.

Verified that:
- The Other devices category was no longer present.
- The previously identified warning icons had disappeared.

## Outcome

Successfully identified unknown devices using Hardware IDs, installed available driver updates, and verified the results using Device Manager.

## Skills Practised

- Windows Device Manager
- Hardware identification
- Hardware IDs
- Basic driver troubleshooting
- Windows Update
- Driver installation verification

## Note

This practical was performed on a personal Windows laptop as a hands-on learning exercise.

## Project Evidence

### Device Manager After Driver Installation

![Device Manager](../Screenshots/device-manager-after-driver-installation.png)
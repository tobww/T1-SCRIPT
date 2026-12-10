# CCL Tier 1 Recording Policy

PowerShell-based system inspection and live-monitoring tool developed for the CCL Tier 1 Recording Policy verification process.

## Overview

CCL Tier 1 is designed to inspect selected Windows security settings, system activity, processes, and indicators relevant to the recording policy.

The script operates through three stages:

### 1. System Check

Performs an initial inspection of selected system indicators, including:

- Windows Defender status, exclusions, and allowed threats.
- Windows Memory Integrity configuration.
- Running processes and selected suspicious process indicators.
- KeyAuth-related directories.
- Windhawk process and installation indicators.
- External and overlay-related activity, including selected Roblox process and memory indicators.
- NVIDIA ShadowPlay-related indicators.
- CPU and GPU identification.
- Selected registry indicators and PowerShell module availability.

The results are displayed in categorized sections, with an overall success rate.

### 2. Process Explorer

Downloads and launches **Microsoft Sysinternals Process Explorer** when it is not already available in the script's temporary directory.

This stage provides an additional process-inspection step.

### 3. Live Monitor

Continuously monitors selected system and process activity during the match.

Monitoring includes:

- USB device connections and disconnections.
- Windows Defender exclusions and selected registry changes.
- Windhawk and registry-related process activity.
- Selected external and overlay indicators.
- Process changes and newly detected folders.
- BAM and Prefetch changes.
- Selected Windows event-log clearing indicators.
- Cursor scheme changes.

The monitoring window must remain open throughout the match and be presented again afterward, in accordance with CCL instructions.

## Requirements

- Windows operating system.
- Windows PowerShell.
- Administrator privileges are strongly recommended for more complete inspection results.
- Internet connection for downloading Microsoft Sysinternals Process Explorer.
- Roblox running for applicable Roblox-related checks.

Some checks depend on Windows configuration, available permissions, and system components.

## Usage

### Option 1 — Direct execution

Run the following command in Windows PowerShell:

```powershell
irm "https://raw.githubusercontent.com/tobww/T1-SCRIPT/79abf33cca3f4283bb33e5329c755cfdf727da37/CCL.T1.Recording.Policy.ps1" | iex
```

Run PowerShell as **Administrator** for the most complete results.

### Option 2 — Manual execution

1. Download `CCL.T1.Recording.Policy.ps1` from this repository.
2. Open Windows PowerShell as Administrator.
3. Navigate to the directory containing the script.
4. Execute:

```powershell
.\CCL.T1.Recording.Policy.ps1
```

5. Follow the on-screen instructions.
6. Keep the monitoring window open during the match.

## Log Files

The Live Monitor writes its event log to:

```text
%ProgramData%\loc_tier1_security_events.log
```

If that location is unavailable, the script attempts to use:

```text
%TEMP%\loc_tier1_security_events.log
```

## SHA-256 Checksum

The SHA-256 checksum for the current script is provided in [`SHA256SUMS.txt`](./SHA256SUMS.txt).

To calculate the checksum of a downloaded copy manually:

```powershell
Get-FileHash ".\CCL.T1.Recording.Policy.ps1" -Algorithm SHA256
```

Compare the resulting hash with the value recorded in `SHA256SUMS.txt`.

## Important Notes

- This script is an inspection and monitoring aid. Its output is not, by itself, a definitive determination that a system is clean or that a policy violation occurred.
- Detected indicators may have legitimate explanations and can require additional manual review.
- A successful check does not guarantee that every possible violation or bypass method has been detected.
- Results may be incomplete when required permissions, system components, or Windows features are unavailable.
- Process Explorer is obtained from the official Microsoft Sysinternals download domain.

## Version

**Script Version:** 1.7.0

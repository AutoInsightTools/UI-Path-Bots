# Payment App Method Update Bot
**Version:** v.0.0.2  
**Platform:** UiPath StudioX 2024.10.12 LTS Enterprise License Per-user Installation License Provider: Orchestrator  
**Team:** The Data Insights + Automation Team  
**Author:** MoonDev-SM  
**Created Date:** Oct 2025  
**Updated Date:** Oct 2025

---

## Table of Contents
1. [Overview](#overview)
2. [Features](#features)
3. [System Requirements](#system-requirements)
4. [Installation](#installation)
5. [Usage](#usage)
6. [File Structure](#file-structure)
7. [Data Processing](#data-processing)
8. [Output Files](#output-files)
9. [Logging](#logging)
10. [Troubleshooting](#troubleshooting)
11. [Technical Details](#technical-details)
12. [Version History](#version-history)
13. [Quick Tips](#quick-tips)

---

## Overview

The **Payment App Method Update Bot** is an automated RPA solution that updates the Payment App Method field to "CREDIT FIFO" for AR (Accounts Receivable) accounts in the Credit Manager portal. The bot intelligently checks the current value before updating, logs all changes, and processes Excel files containing AR numbers efficiently.

**Key Purpose:**  
Automate the bulk update of payment application methods from "INVOICE MATCH" or other values to "CREDIT FIFO" for standardized payment processing.

---

## Features

### Core Capabilities
- **Fully Automated Updates** - Processes multiple AR accounts without manual intervention
- **Smart Detection** - Checks current value before updating to avoid unnecessary changes
- **Intelligent Logging** - Different messages for "changed" vs "no change needed"
- **Excel Integration** - Reads input from Excel, writes results back with timestamps
- **Browser Automation** - Works with Chrome browser and Credit Manager web portal

### Update Features
- **Current Value Check** - Verifies Payment App Method before changing
- **Conditional Update** - Only updates if value is NOT "CREDIT FIFO"
- **Save Confirmation** - Handles popup confirmation after save
- **Status Logging** - Records whether change was made or skipped
- **Error Recovery** - Continues processing even if one record fails

### Reporting Features
- **Detailed Status Logging** - Records "Processed" or "Failed to process" for each account
- **Change Tracking** - Documents whether field was changed or already correct
- **Timestamp Recording** - Logs exact processing time for each AR number
- **Excel Output** - Creates three new columns (BC, BD, BE) with results

---

## System Requirements

### Required Software
- **Operating System:** Windows 10 or later
- **RPA Platform:** UiPath StudioX 2024.10.12 LTS Enterprise License
- **License Type:** Per-user Installation, License Provider: Orchestrator
- **Browser:** Google Chrome (latest version)
- **Office Suite:** Microsoft Excel 2016 or later

### Required Access
- **Credit Manager Portal:** Valid login credentials
- **Browser URL:** https://efsportal.efsllc.com/CreditManagerWeb/Customer
- **Permissions:** Read/Write access to AR account records
- **Excel Permissions:** Ability to modify input files

### UiPath Packages Required
- UiPath.Excel.Activities (v2.20+)
- UiPath.UIAutomation.Activities (v23.10+)
- UiPath.System.Activities (v23.10+)

---

## Installation

### Step 1: Download Project Files
1. Download the UiPath project folder
2. Extract to your local machine (e.g., `C:\RPA\PaymentAppMethod_Update\`)

**Note:** This bot requires UiPath StudioX 2024.10.12 LTS Enterprise License with per-user installation. License is provided through Orchestrator.

### Step 2: Open in UiPath StudioX
1. Launch UiPath StudioX
2. Click **Open** → Select project folder
3. Verify all dependencies are installed (check **Manage Packages**)

### Step 3: Configure Chrome Extension
1. Ensure UiPath Chrome extension is installed and enabled
2. Navigate to `chrome://extensions/`
3. Verify "UiPath Web Automation" is active

### Step 4: Test Connection
1. Open Chrome browser manually
2. Navigate to Credit Manager portal
3. Log in with credentials
4. Verify you can access the Customer search screen

### Final Directory Structure
```
[Project Folder]/
├── Main.xaml (Primary workflow)
├── project.json (Project configuration)
├── Returned Payment Scenario Matrix.xlsx (Input template)
└── README.md (This file)
```

---

## Usage

### Basic Operation

#### 1. Prepare Input File
- Open your Excel file containing AR numbers
- Ensure file has a sheet named **"90 & Match"**
- Verify column headers exist in Row 1
- Confirm **"AR_NUMBER"** column contains valid AR account numbers

**Required Input Format:**
| AR_NUMBER | ...other columns... |
|-----------|---------------------|
| 12345 | |
| 67890 | |

#### 2. Execute Bot
1. Open `Main.xaml` in UiPath StudioX
2. Click **Run** (F5) or **Debug** (F6)
3. **Browse for File** dialog appears → Select your Excel file
4. Bot opens Chrome browser automatically
5. Processing begins for each AR number

#### 3. Monitor Execution
- Bot navigates Credit Manager portal automatically
- Watch for status messages in Output panel
- Each AR number is processed sequentially
- Browser returns to search screen between accounts

#### 4. Review Results
- Open the processed Excel file
- Check columns **BC, BD, BE** for results
- Review "Processed" entries to see if changes were made
- Investigate any "Failed to process" entries

### Processing Workflow

**For Each AR Number:**
1. ✅ Type AR number in search field
2. ✅ Click Search button
3. ✅ Double-click carrier name to open record
4. ✅ Click Payment tab
5. ✅ Get Payment App Method value
6. ✅ If already "CREDIT FIFO" → Log no change, click Return
7. ✅ If NOT "CREDIT FIFO" → Change to CREDIT FIFO, save, log change, click Return
8. ✅ Repeat for next AR number

---

## File Structure

### Input File Requirements

**Location:** User-selected via file browser  
**Formats:** .xlsx, .xls, .xlsm, .xlsb  
**Sheet Name:** Must contain "90 & Match"  
**Required Column:** AR_NUMBER

**Sample Structure:**
```
Sheet: "90 & Match"
Row 1: [Headers including AR_NUMBER]
Row 2+: [Data rows with AR numbers]
```

### Output File Structure

**Same file as input with 3 new columns added:**

| Column | Header | Data Type | Content |
|--------|--------|-----------|---------|
| BC | Processing Status | Text | "Processed" / "Failed to process" |
| BD | Processing Log Details | Text | Change status or error message |
| BE | Processing Time Stamp | DateTime | YYYY-MM-DD HH:MM:SS |

### Browser Navigation Structure

**Portal Flow:**
```
Search Screen
    ↓ [Type AR, Click Search]
Account List
    ↓ [Double-click carrier name]
Account Detail Screen
    ↓ [Click Payment Tab]
Payment Tab
    ↓ [Check Payment App Method]
    ├─ If CREDIT FIFO → Log "No change" → Return
    └─ If NOT CREDIT FIFO → Select CREDIT FIFO → Save → OK → Log "Changed" → Return
    ↓
Back to Search Screen
```

---

## Data Processing

### Update Logic Flow

```
START
  ↓
1. Navigate to AR account
  ↓
2. Click Payment Tab
  ↓
3. Get Payment App Method value
  ↓
4. IS IT "CREDIT FIFO"?
  ├─ YES (Already Correct)
  │   ↓
  │   Write: "Processed"
  │   Write: "Success: No change needed. Payment method was already CREDIT FIFO."
  │   Click Return
  │   ↓
  │   Next AR Number
  │
  └─ NO (Needs Update)
      ↓
      Select "CREDIT FIFO" from dropdown
      ↓
      Click Save button
      ↓
      Click OK on confirmation popup
      ↓
      Write: "Processed"
      Write: "Success: Payment method changed to CREDIT FIFO."
      Click Return
      ↓
      Next AR Number
```

### Field Update Method

**Target Field:**
- **Field Name:** Payment App Method
- **Element ID:** `abc`
- **Element Name:** `request.contract.pmtAppMethod`
- **Element Type:** Dropdown (SELECT)
- **Location:** Payment tab

**Possible Values:**
- INVOICE MATCH
- CREDIT FIFO
- (Other values may exist)

**Bot Behavior:**
- Checks current value using Get Text
- Only changes if NOT "CREDIT FIFO"
- Selects "CREDIT FIFO" from dropdown
- Saves and confirms change

### Error Handling Strategy

**Try-Catch Block:**
- Wraps entire processing sequence for each AR number
- Catches any exceptions (element not found, timeout, etc.)
- Logs error to Excel column BD
- Continues to next AR number without stopping execution

**Failure Scenarios:**
- Element not found → Error logged with exception message
- Timeout waiting for page → Error logged
- Confirmation popup not found → Error captured and logged
- Save operation failed → Error documented

---

## Output Files

### Excel Results Format

**Column BC - Processing Status:**
- `Processed` - AR account processed successfully (changed or verified)
- `Failed to process` - Exception occurred during processing

**Column BD - Processing Log Details:**
- No Change: `"Success: No change needed. Payment method was already CREDIT FIFO."`
- Changed: `"Success: Payment method changed to CREDIT FIFO."`
- Error: `"Element not found: Search button"` (example)

**Column BE - Processing Time Stamp:**
- Format: `YYYY-MM-DD HH:MM:SS`
- Example: `2025-10-07 14:23:45`
- Uses system local time

### Credit Manager Updates

**For Accounts Needing Update:**
- Payment App Method changed to "CREDIT FIFO"
- Change triggers save confirmation popup
- Account history updated with modification
- No other fields modified by bot

**For Accounts Already Set:**
- No changes made to account
- No save operation performed
- No audit trail created (read-only operation)

---

## Logging

### Excel-Based Logging

**Primary Log Location:** Columns BC, BD, BE in input file

**Log Entry Components:**
1. **Status Code** (BC): Quick reference for result
2. **Detailed Message** (BD): Specific information about outcome
3. **Timestamp** (BE): When processing occurred

**Sample Log Entries:**

| AR_NUMBER | BC | BD | BE |
|-----------|----|----|-----|
| 12345 | Processed | Success: No change needed. Payment method was already CREDIT FIFO. | 2025-10-07 14:23:45 |
| 67890 | Processed | Success: Payment method changed to CREDIT FIFO. | 2025-10-07 14:24:12 |
| 11111 | Failed to process | Element not found: Payment App Method dropdown | 2025-10-07 14:25:01 |

### UiPath Output Panel

**Console Logging:**
- `Info` level: "Processing AR Number: 12345"
- `Warn` level: "Failed to process AR Number: 67890. Error: [message]"
- Visible during execution in UiPath StudioX

---

## Troubleshooting

### Common Error Messages

| Error Message | Cause | Solution |
|--------------|-------|----------|
| "Cannot find input file" | File path invalid or file moved | Ensure file exists at selected location |
| "Sheet '90 & Match' not found" | Sheet renamed or missing | Verify exact sheet name (case-sensitive) |
| "Column 'AR_NUMBER' not found" | Column header missing/misspelled | Add or correct column header in Row 1 |
| "Search button not found" | Not on correct screen | Ensure bot clicked Return before next search |
| "Payment App Method dropdown not found" | Payment tab not selected or timeout | Increase wait time or verify tab navigation |
| "Confirmation popup not found" | Save didn't complete or popup appeared too quickly | Add delay between Save and OK click |

### Browser Issues

**Chrome Not Opening:**
1. Verify Chrome is installed
2. Check UiPath Chrome extension is enabled
3. Close any existing Chrome instances
4. Restart UiPath StudioX

**Selectors Not Working:**
1. Use **UI Explorer** to inspect elements
2. Update selectors in activities
3. Verify Chrome version compatibility
4. Check if page structure has changed

### Excel Processing Issues

**File Not Updating:**
- Ensure file is not open in Excel during execution
- Check write permissions on file
- Verify file is not read-only

**Columns Not Created:**
- Confirm bot has write access
- Check Excel version compatibility (2016+)
- Verify no protected sheets

### Element Not Found Solutions

**For Payment Tab:**
```xml
<webctrl type='' parentid='creditForm' tag='LI' check:innerText='Payment' />
```

**For Payment App Method Dropdown:**
```xml
<webctrl id='abc' name='request.contract.pmtAppMethod' tag='SELECT' />
```

**For Confirmation Popup OK Button:**
```xml
<webctrl parentid='alert' tag='TABLE' />
<webctrl aaname=' ' parentid='alert_content' tag='DIV' check:innerText='OK' />
```

---

## Technical Details

### Architecture Overview

**Single Workflow Design:**

#### Main Workflow (Main.xaml)
**Purpose:** Complete update process from start to finish

**Key Components:**
- File selection dialog
- Browser automation scope
- Excel application scope
- For Each Row loop
- Conditional logic (If/Else)
- Try-Catch error handling

**Processing Flow:**
1. User selects input file
2. Opens Chrome to Credit Manager portal
3. Opens Excel file
4. Writes column headers (BC, BD, BE)
5. Iterates through each row
6. Checks and updates Payment App Method
7. Logs results to Excel
8. Saves file after each row

#### UiPath Activities Used

**Excel Activities:**
- `Excel Application Scope` - Manages Excel file operations
- `For Each Excel Row` - Iterates through data
- `Write Cell` - Updates result columns

**Browser Activities:**
- `Use Browser Chrome` - Manages Chrome instance
- `Type Into` - Enters AR number
- `Click` - Navigates buttons/tabs
- `Get Text` - Extracts field value
- `Select Item` - Changes dropdown value

**Flow Control:**
- `If` - Conditional logic for update decision
- `Sequence` - Groups activities
- `Try-Catch` - Error handling

### Selector Strategy

**Stable Selectors:**
- Use `id` attributes when available (`id='abc'`)
- Use `name` attributes for form fields (`name='request.contract.pmtAppMethod'`)
- Anchor to nearby static elements
- CV (Computer Vision) as backup method

**Critical Selectors:**
1. **Payment Tab:** `<webctrl parentid='creditForm' tag='LI' check:innerText='Payment' />`
2. **Dropdown:** `<webctrl id='abc' name='request.contract.pmtAppMethod' tag='SELECT' />`
3. **Save Button:** `<webctrl parentid='saveContractForm' tag='DIV' check:innerText='Save' />`
4. **OK Button:** `<webctrl parentid='alert_content' check:innerText='OK' />`

### Performance Considerations

**Execution Speed:**
- Average: 30-45 seconds per AR number
- Depends on page load times
- Network latency impacts duration
- Already-correct accounts process faster (no save operation)

**Memory Usage:**
- Minimal - processes one row at a time
- Excel file kept open in memory
- Browser session reused across rows

**Scalability:**
- Tested with up to 100 AR numbers
- Recommended batch size: 50 records
- Can run 24/7 with proper error handling
- UiPath StudioX 2024.10.12 LTS provides stable execution

---

## Version History

### v.0.0.2 (Current - Oct 2025)
**Initial Release:**
- ✅ Payment App Method update functionality
- ✅ Smart detection (checks before updating)
- ✅ Excel input/output integration
- ✅ Browser automation with Chrome
- ✅ Conditional update logic (only changes if needed)
- ✅ Save confirmation popup handling
- ✅ Error handling and logging
- ✅ Detailed status messages (changed vs no change)

**Platform:**
- Built on UiPath StudioX 2024.10.12 LTS Enterprise License
- Per-user Installation with Orchestrator license provider
- Developed by The Data Insights + Automation Team

**Known Issues:**
- Page load times vary by network speed
- Confirmation popup may appear with slight delay

**Future Enhancements:**
- Add retry logic for transient failures
- Support for multiple target values (not just CREDIT FIFO)
- Email notification on completion
- Summary report with count of changed vs unchanged

---

## Quick Tips

### Best Practices

**Before Running:**
- ✅ Close Excel file before execution
- ✅ Ensure Chrome is not in use
- ✅ Verify Credit Manager login session is active
- ✅ Backup original Excel file
- ✅ Test with small batch (5-10 records) first

**During Execution:**
- ✅ Do not interact with Chrome window
- ✅ Monitor Output panel for errors
- ✅ Watch for unexpected popups
- ✅ Let bot complete fully before closing

**After Completion:**
- ✅ Review all "Failed to process" entries
- ✅ Verify changes in Credit Manager for sample accounts
- ✅ Compare "changed" vs "no change" counts
- ✅ Archive processed files with results

### Performance Tips

**Optimize Speed:**
- Run during off-peak hours for faster page loads
- Close unnecessary applications
- Use wired network connection if possible
- Process in batches of 25-50 records

**Improve Reliability:**
- Update Chrome to latest version
- Clear browser cache before run
- Ensure stable internet connection
- Keep UiPath StudioX packages updated

### Usage Notes

**Processing Time:**
- Small batch (10 records): ~5-8 minutes
- Medium batch (50 records): ~25-40 minutes
- Large batch (100 records): ~50-75 minutes
- Time reduced if many accounts already have CREDIT FIFO

**System Resources:**
- CPU: Minimal usage during wait times
- RAM: ~200MB for UiPath StudioX + Chrome
- Network: Constant connection required

**Data Integrity:**
- Original AR data never modified except Payment App Method
- Only adds new columns to Excel
- Changes saved to Credit Manager only after confirmation
- All original files preserved

---

## Support

**For Technical Issues:**
- Review detailed error messages in Column BD
- Check UiPath StudioX Output panel for additional logs
- Use UI Explorer to debug selector issues
- Contact MoonDev-SM or The Data Insights + Automation Team

**For Business Logic Questions:**
- Consult Credit Manager user guide
- Contact collections team for policy clarification
- Verify CREDIT FIFO is correct payment method for use case

**For Enhancement Requests:**
- Submit via your organization's change management process
- Include specific use case and expected benefit
- Provide sample data for testing

---

**License:** Internal use only - The Data Insights + Automation Team © 2025  
**Maintained by:** MoonDev-SM | The Data Insights + Automation Team  
**Last Updated:** Oct 2025

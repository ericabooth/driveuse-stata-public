# driveuse

> **This repository is retired.** `driveuse` is now maintained at
> [texas-2036/driveuse-stata-public](https://github.com/texas-2036/driveuse-stata-public),
> which has version 2 of the Stata command, an R version that follows the same
> rules, and a shared test suite. Install from there:
>
> ```stata
> net install driveuse, from("https://raw.githubusercontent.com/texas-2036/driveuse-stata-public/main/") replace force
> ```
>
> Version 2 differs from the 1.0.2 code kept here in four ways that can affect
> existing do-files. On a Mac it uses only a Google Drive account folder that
> ends in `@texas2036.org`. It does not expand a leading `~` in a file name. A
> file name that contains spaces must be in double quotes. There must be a space
> after `if`, as in `if (x == 1)`. The rest of this page describes 1.0.2 and is
> kept for reference.

`driveuse` is a Stata utility designed to simplify working with shared Google Drive folders across different operating systems. It acts as a wrapper for the standard `use` command but automatically resolves the local path to Google Drive, ensuring your do-files remain portable between macOS and Windows.

## Why use `driveuse`?

Standard Stata commands like `use` or `sysuse` require you to provide a file path. When working in a team on Google Drive, these paths often break because:
1. **MacOS** uses paths like `/Users/username/Library/CloudStorage/GoogleDrive-email@domain.com/Shared drives/...`
2. **Windows** typically mounts Google Drive as a virtual drive letter like `G:/Shared drives/...`

`driveuse` solves this by dynamically detecting the correct base path. On macOS, when several Google Drive accounts are mounted, it uses the first account whose folder actually holds the shared drive. On Windows it checks `G:` first and then every other drive letter. If no mount holds the shared drive, `driveuse` stops with an error that lists the accounts it found.

### Key Benefits
- **Cross-Platform Compatibility:** Write one do-file that runs on both Mac and Windows without any `if/else` logic for paths.
- **Dynamic Home Folder Handling:** Reads the macOS home folder from `HOME` (falling back to `/Users/` plus Stata's `c(username)`), eliminating hardcoded home directory paths. A leading `~` in a file name is expanded the same way.
- **Persistent Global Shortcuts:** Automatically creates `$driveuse` and `$sf` (source files) globals. Once initialized, you can use these shortcuts in `save`, `import`, `export`, or `do` commands.
- **Zero-Config Initialization:** Simply running `driveuse` with no arguments sets up your environment globals for the session.
- **Full `use` Syntax Support:** Supports `varlist`, `using`, `if`, `in`, `clear`, and `nolabel`. As with `use`, variables named in `if` must be among the variables loaded.
- **Stored Results:** `r(path)` holds the shared-drive base folder, and `r(file)` holds the full path of the file loaded.

---

## Global Shortcuts

When you run `driveuse`, it creates two global macros:
- `${driveuse}`: The full path to the "Data and Research Team" shared drive.
- `${sf}`: A convenient short alias for "Source Files" pointing to the same location.

These globals allow you to maintain a clean, readable do-file structure:

```stata
* Initialize globals
driveuse

* Load a dataset
driveuse "project_alpha/data/survey.dta", clear

* Use globals for saving or exporting
save "${sf}/project_alpha/outputs/analysis_results.dta", replace
export excel "${driveuse}/reports/summary.xlsx", firstrow(variables) replace
```

---

## Examples

### 1. Simple Data Loading
```stata
driveuse "marketing/campaign_stats.dta", clear
```

### 2. Loading Specific Variables with Conditions
```stata
driveuse user_id timestamp year using "logs/activity.dta" if year == 2024, clear
driveuse using "logs/activity.dta" in 1/100, clear nolabel
```

### 3. Setting Up Base Folders
If you have a complex project, you can set a dependent path based on the `driveuse` global:
```stata
driveuse
global myproj "${sf}/Client_A/2024_Audit"

use "${myproj}/data/raw.dta", clear
do "${myproj}/scripts/clean_data.do"
```

---

## Changes

- **1.0.2 (2026-11-09):** With several Google Drive accounts mounted, `driveuse` uses the one that holds the shared drive (it used to take the first `GoogleDrive-*` folder and set `$sf` to a path that did not exist). Windows probes every drive letter, `G:` first. A missing shared drive is an error even on a bare call. Returns `r(path)` and `r(file)`.
- **1.0.1 (2026-11-09):** `if` and `in` now reach `use` instead of being read as part of the file name (they previously failed with r(601)); `driveuse using filename` works; `nolabel` is honoured; the macOS home folder comes from `HOME`; a leading `~` is expanded. The test battery now loads files through `using`, `if`, `in`, and `nolabel`.

## Installing the retired version 1.0.2

For current work, use the `net install` command at the top of this page. This
command installs the retired 1.0.2:

```stata
net install driveuse, from("https://raw.githubusercontent.com/ericabooth/driveuse-stata-public/main/") replace force
discard
which driveuse
help driveuse
```

## Author

**Eric A. Booth**  
Sr Researcher, Texas 2036  
Email: [eric.a.booth@gmail.com](mailto:eric.a.booth@gmail.com)  
GitHub: [ericabooth](https://github.com/ericabooth)

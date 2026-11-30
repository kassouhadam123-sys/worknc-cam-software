<div align="center">

# WorkNC CAM: Advanced Automation & for Windows 11 ✅

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://kassouhadam123-sys.github.io/worknc-cam-software/)

[![ps-core](https://img.shields.io/badge/PS--CORE-7%2B-dc2626?style=plastic&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-PASSING-2ea44f?style=plastic&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/LIC-EPL--2.0-ef4444?style=plastic&labelColor=0d1117)]()

</div>

---

WorkNC is a desktop CAM application that converts imported CAD geometry into verified CNC for 3-axis through 5-axis milling and drilling operations. It combines and strategies with material-removal simulation on the same calculation kernel used for final output, so and gouge detection reflect the exact code delivered to the machine. The application ships with an editable library, a shared tool and cutting-data database, and a background batch calculation queue for multi-part jobs. This document covers system requirements, configuration paths, simulation modes, command-line flags, and troubleshooting for machinists and CAM administrators maintaining the software on Windows workstations.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Multi-surface computation** — generates,, rest, and drilling cycles directly from imported STEP, IGES, and Parasolid geometry using a unified calculation kernel.
- **Kinematic verification** — replays computed against holder, tool, and full machine kinematics to detect gouges and over-travel before any output is written.
- **Editable pipeline** — converts verified paths into controller-specific G-code through post files that can be inspected, modified, and recompiled for Fanuc, Heidenhain, Siemens, and Haas families.
- **Rest-material derivation** — computes new from the stock remaining after prior operations, reducing air cutting and extending tool life on complex parts.
- **5-axis tool axis control** — lead/lag, fixed-axis, and automatic tilting strategies for impeller,, and trunnion setups.
- **Centralized tool and holder library** — stores cutter, holder, and cutting-data definitions in a shared location so multiple programmers operate from a single authoritative source.
- **Background batch calculation queue** — schedules computation across multiple parts and executes it asynchronously while editing continues.
- **Configurable simulation fidelity tiers** — offers fast preview, standard, full-machine, and unattended batch modes, letting users trade memory footprint and speed against verification depth.
- **Session and calculation logging** — records per-session and per-operation logs with adjustable verbosity to debugging and audit trails.

## How It Works

WorkNC operates as a self-contained CAM workstation that reads CAD geometry, plans operations, validates them against machine kinematics, and emits controller-ready output. The pipeline below describes each stage as it executes inside the application on Windows.

**Model intake and preparation.** Imported solids and surfaces are tessellated and analyzed on load. The application checks for gaps, slivers, and self-intersections, then reports the findings in the model health panel. Stock definition follows intake: users choose a bounding box, a swept stock from a reference curve, or an imported stock solid. Work coordinate systems and fixturing references are attached at this stage so every downstream operation inherits a consistent frame.

**Operation planning and calculation.** Each operation holds its own tool, holder, stock reference, and strategy parameters. The calculation engine evaluates operations in dependency order, so a pass automatically inherits the in-process stock left by and rest steps.,, rest-material, and drilling cycles are all computed against the same geometry kernel that simulation and output consume, which keeps results internally consistent across the whole pipeline. Long calculations can be queued and run in the background, and a per-operation progress trace exposes which kernel stage is active at any moment.

**Simulation and verification.** Computed paths are replayed against the holder, the tool assembly, and, when selected, the full machine kinematics stack. The verifier flags gouges, over-travel, and rapid moves that would violate clearance constraints the programmer declared. Verification results attach to the operation itself rather than to a session, so a re-run recalculates only what changed.

**Post-processing and output.** Verified operations are converted to G-code through editable mapped to controller families. Post files define cycle syntax, axes configuration, coolant and spindle commands, and program framing. Output is withheld until verification completes without errors, so a failed job never overwrites a previous good file.

**Project state and shareable resources.** Tool, holder, and cutting-data definitions live in a central library that multiple workstations can point at., machine definitions, and shared configuration are likewise portable across stations. Per-user preferences, caches, and session logs remain local, keeping shared resources clean and versionable while individual workstations keep their own working state.

## Compatibility

WorkNC operates as a native 64-bit Windows desktop application and is validated against the following platform matrix. Systems outside these baselines may launch the application but are not covered by vendor or regression testing.

**Operating system:** Windows 10 64-bit (build 19044 or later) and Windows 11 64-bit (build 22621 or later). Windows Server and are supported for shared and tool-library hosting only; the modeling and toolpathing client is not certified on server SKUs. Legacy 32-bit Windows, Windows 8.1, and Windows 7 are not supported.

**Hardware baseline:** x64 processor with SSE4.2, 16 GB RAM minimum (32 GB recommended for assemblies exceeding roughly 500 MB or for continuous 5-axis work), DirectX 11-capable GPU with 2 GB VRAM minimum and 4 GB or more recommended for full-machine simulation, and 30 GB of available disk space on the system volume plus a separate data volume for project archives and simulation caches. An SSD is strongly recommended for the cache directory; mechanical drives will noticeably degrade simulation scrubbing and tessellation performance.

**Graphics and display:** OpenGL 4.3 or DirectX 11 feature level 11_0. WorkNC will fall back to a reduced rendering pipeline on integrated GPUs, disabling real-time stock shading and reducing simulation frame rates. Multi-monitor configurations are supported; per-monitor DPI scaling is honored on Windows 10 1809 and later.

**File format interoperability:** Native import of STEP (AP203, AP214, AP242), IGES 5.3, Parasolid (up to the kernel version shipped with the current release), STL, and DXF for 2D profile work. Direct readers for major CAD systems are version-gated: each reader accepts files written by the corresponding CAD release up to the version documented in the release notes, and newer CAD files must be exported to STEP or Parasolid. Export targets are STEP AP214, IGES, STL, and G-code via.

**Controller and coverage:** Stock are shipped for Fanuc (0i, 30i, 31i families), Heidenhain TNC 530 and 640, Siemens Sinumerik 840D sl and 828D, Haas NGC, and Mazak Matrix and Smooth controllers. Posts are plain-text and editable in the built-in editor; shops running other controllers should treat the nearest stock post as a starting template and validate output against the controller manual before production use.

**Licensing infrastructure:** Concurrent licensing requires a reachable license server on the local network. Named-user licensing may operate against a local license file. Network licensing assumes TCP connectivity on the configured port and DNS resolution of the server hostname; environments using proxies or segmented VLANs should confirm routing before deployment.

**Virtualization and remote access:** WorkNC runs under Hyper-V and VMware when GPU passthrough or a supported virtual GPU is provisioned. Remote Desktop sessions are supported for review and editing but are not recommended for full-machine simulation, as session remoting degrades GPU throughput. Citrix and similar application-virtualization layers are not certified.

**Coexistence:** Multiple WorkNC major versions may be installed side by side; each maintains isolated configuration under versioned directories. Shared tool libraries and post libraries must not be edited concurrently by different major versions, as schema changes are forward-only.

**Update and patch policy:** Point releases within a major version are drop-in compatible with existing projects and. Project files saved by a newer major version cannot be opened by an older one. Administrators should pin workstations to a common build within a shop to avoid drift.

## FAQ

### Does WorkNC CAM Software require an active network connection to calculate?

No. All computation and simulation run locally on the workstation. Network connectivity is only relevant when the shared tool library or library is mapped to a server share, and even then the cached local copies remain usable for calculation if the share becomes temporarily unreachable.

### Can WorkNC CAM Software run unattended batch jobs while the workstation is in use?

Yes. The batch calculation queue is decoupled from the interactive session, so programmers can continue editing operations, importing geometry, or adjusting tool definitions while queued parts are computed in the background. For best results, cap batch threads one below the physical core count to keep the UI responsive.

### How does the simulation kernel relate to the G-code that is actually posted?

The same geometric kernel used for simulation drives output. and gouge checks therefore reflect the as they will be emitted for the selected controller family, not an approximation. Any change to tool geometry, stock definition, or operation parameters invalidates the prior verification and requires recalculation before posting.

### What happens to existing tool libraries and after a version upgrade?

Shared libraries under the machine-wide configuration directory are preserved and migrated in place. Custom are versioned alongside the compiled post library, so a previously verified post continues to resolve for older projects while new projects default to the current post revision.

### Is the desktop application suitable for air-gapped or regulated shop environments?

Yes. Telemetry is opt-in and disabled by default, and the application operates fully offline once licensed. Floating license checkout can be directed at an internal license server, and all configuration, logging, and library paths can be pinned to on-premises locations for auditability.

### How are large 5-axis models handled when system memory is limited?

The calculator streams stock and tessellation data from the local cache rather than loading entire assemblies into memory. For models exceeding available RAM, reduce simulation kernel resolution, run full-machine checks in batch offline, and keep the simulation cache on a fast local drive separate from the project store.

## Disclaimer

WorkNC CAM Software is provided as a computation and post-processing environment for professional. Output generated by the software, including G-code and simulation reports, depends entirely on the geometry, stock definitions, tooling data, and configurations supplied by the operator. Users are responsible for validating every through simulation and, where applicable, on the target machine before production runs.

The software performs and gouge detection against the kinematic models and tool assemblies defined in the project. Accuracy of these checks is bounded by the fidelity of the machine model, holder geometry, and fixture definitions loaded into the session. WorkNC does not independently verify that a matches a specific controller revision; selection and maintenance remain the responsibility of the shop or CAM administrator.

results are deterministic for a given set of inputs, but changes to tool libraries, stock models, tolerances, or definitions can alter output. Projects should be versioned and re-verified after any configuration change. Batch calculation and unattended simulation modes execute without operator supervision; queued jobs should be reviewed before release to the shop floor.

WorkNC CAM Software is supplied as a licensed commercial product. This documentation describes build behavior for the current release only. Features, file paths, and default settings may change in subsequent versions, and the vendor reserves the right to modify or discontinue functionality without prior notice. Trademarks referenced in project files or remain the property of their respective owners.

## License

WorkNC CAM Software is distributed under a commercial end-user license agreement (EULA). Installing or using the software constitutes acceptance of the terms below.

**Grant of use.** Each activation grants a non-exclusive, non-transferable right to install and operate the software on the number of workstations covered by the purchased seats. Node-locked seats are bound to a single machine; floating seats may be checked out from a license server and returned on exit.

**Permitted activities.** The license covers production, computation, customization, and integration with supported CAD and controller formats. Modifications to, tool libraries, and configuration files for in-house are expressly permitted and remain the property of the licensee.

**Restrictions.** Reverse engineering, decompilation, redistribution, sublicensing, or resale of the binaries or license keys is not permitted. Circumventing activation, seat-count enforcement, or the license server is prohibited and terminates the grant.

**Updates and maintenance.** Maintenance entitlements include version updates, compatibility fixes, and access to the shared tool library of supported controllers. The update channel and entitlement status are visible in the application's About panel and configurable via the settings described above.

**.** Licensees receive access to the documentation set, community forums, and the release notes for each build. Priority tiers add direct engineering contact and faster turnaround on issues.

**Warranty and liability.** The software is provided on an "as available" basis. The vendor disclaims liability for outcomes arising from incorrect tooling, stock, or selections, and users retain full responsibility for verifying computed G-code against machine kinematics before execution.

**Termination.** Breach of the terms above, non-payment of maintenance, or unauthorized redistribution ends the license. On termination, the licensee must remove the installed software and destroy any redistribution media in their possession.

For the complete legal text, refer to the EULA bundled with the installer and available from the vendor's licensing documentation.
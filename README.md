# CardDemo Minimal Version

This repository is a **simplified subset** of the original **AWS Mainframe Modernization CardDemo** application.  
The goal of this minimal version is to focus on just a few core workflows of the original mainframe application without all of the optional modules and supporting artifacts.  

## What’s Included

Only the programs and copybooks required to demonstrate the following features are included:

| Feature/Workflow | COBOL Program | Copybooks |
| --- | --- | --- |
| **Sign‑on screen** – prompts a user for a user ID and password, validates input and displays messages | `COSGN00C.cbl` | `COCOM01Y.cpy`, `COSGN00.CPY`, `COTTL01Y.cpy`, `CSDAT01Y.cpy`, `CSMSG01Y.cpy`, `CSUSR01Y.cpy` |
| **User list** – lists users from the security file and allows selection/navigation | `COUSR00C.cbl` | `COCOM01Y.cpy`, `COUSR00.CPY`, `COTTL01Y.cpy`, `CSDAT01Y.cpy`, `CSMSG01Y.cpy`, `CSUSR01Y.cpy` |
| **Transaction list** – lists transactions from the transaction file with paging and selection | `COTRN00C.cbl` | `COCOM01Y.cpy`, `COTRN00.CPY`, `COTTL01Y.cpy`, `CSDAT01Y.cpy`, `CSMSG01Y.cpy`, `CVTRA05Y.cpy` |

The `app/cbl` directory contains the CICS COBOL programs for each workflow.  
The `app/cpy` directory contains common copybooks (communication area, screen titles, date/time routines, messages, user security structures and a transaction record).  
The `app/cpy‑bms` directory contains the BMS map copybooks used by the programs.  

### Not Included

Most of the original CardDemo application has been intentionally removed to keep this repository small and focused.  
You will not find the optional authorization, transaction type, or VSAM/MQ modules, nor the full set of batch JCL, assembler programs, or additional copybooks.  

## Usage

This repository is provided for educational purposes.  If you have a CICS COBOL development environment you can compile the programs under `app/cbl` and assemble the BMS maps under `app/cpy‑bms`.  
The copybooks under `app/cpy` must be made available to the compiler’s copy library.  

Refer to the [original CardDemo repository](https://github.com/aws-samples/aws-mainframe-modernization-carddemo) for complete installation instructions, additional features, sample data and deployment details.  

## License

The contents of this repository are licensed under the Apache 2.0 License.  See the `LICENSE` file for more information.

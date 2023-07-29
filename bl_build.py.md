# bl_build.py
bl_build is stored at: `.\tools\bl_build.py`

## Generating Sensitive Information
### Data Generation
The following items are randomly generated, and are each 16 (0x10) bytes:
- the AES-GCM key
- the header/additional authenticated data

### Storage
Both items are stored in the files:
- secret_build_output.txt, for use by fw_protect.py
- keys.h, for use by the Stellaris bootloader

## Building the Bootloader
After the keys are generated, bl_build.py builds the bootloader.  
The bootloader source code is stored at: `.\bootloader\src\bootloader.c`
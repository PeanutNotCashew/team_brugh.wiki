# Welcome to the Team Brugh wiki!
This wiki will detail how we are implementing our security.

## The CIA Triad
Confidentiality: This is guaranteed by the use of AES encryption, specifically AES-GCM encryption, which implements AES-CTR.  
Integrity: The GHASH should prevent tampering of data.  
Authenticity: The use of keys known only by the 'factory' and bootloader should provide authenticity.

## Libraries
The Python cryptography library we will be using is PyCryptodome.  
The C cryptography library we will be using is BearSSL.

## Important Files
- bootloader.c: The bootloader for the Stellaris emulator
- bl_build.py: Generates keys and compiles bootloader code
- fw_protect.py: Encrypts and packs the firmware and release message into packets
- fw_update.py: Takes packets and pushes to the emulator
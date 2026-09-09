# Grub Bootloader

A minimal x86 bootloader written in assembly language that demonstrates the fundamentals of boot process, partition table parsing, and disk I/O operations.

## Description

Grub Bootloader is a 512-byte Master Boot Record (MBR) bootloader written in NASM assembly. It implements the essential functionality required to boot a computer system, including:

- **Boot signature validation** - Contains the standard 0xAA55 signature at the end of the sector
- **Partition table support** - Parses MBR partition table to find bootable partitions
- **Self-relocation** - Can relocate itself from 0x7C00 to 0x7800 for proper operation
- **Disk I/O operations** - Uses BIOS INT 0x13 interrupts to read disk sectors
- **Text output** - Provides a print function for displaying status messages
- **CHS addressing** - Converts partition information to Cylinder-Head-Sector format for disk access

The bootloader is designed to be educational, showing how modern operating systems start from the most basic level.

## Requirements
- **NASM** (Netwide Assembler) - for assembling the bootloader code
- **LD** (GNU Linker) - for linking the object files
- **QEMU** (optional) - for testing the bootloader in a virtual machine
- **Make** - for building the project

### Installation

On Debian/Ubuntu:
```bash
sudo apt-get install nasm binutils qemu-system-x86 make
```

On Fedora/RHEL:
```bash
sudo dnf install nasm binutils qemu-system-x86 make
```

On macOS:
```bash
brew install nasm qemu
```

## Usage

### Building the Bootloader

The project uses a Makefile for easy building:

```bash
# Clean previous builds and create the bootloader
make

# Or clean only
make clean
```

This will:
1. Assemble `bootloader.asm` to `bootloader.o`
2. Link using the custom linker script `bootloader.ld` to create `bootloader.elf`
3. Convert to raw binary format with `objcopy`
4. Pad to exactly 512 bytes (standard MBR size)
5. Output the final `bootloader` binary

### Testing with QEMU

To test the bootloader in a virtual machine:

```bash
make qemu
```

This launches QEMU with:
- `-nographic`: No graphical output (uses serial console)
- `-hda bootloader`: Uses the bootloader as a hard disk image
- `-m 512`: 512MB of RAM

### Manual QEMU Command

If you prefer to run QEMU manually:

```bash
qemu-system-i386 -nographic -hda bootloader -m 512
```

## Project Structure

```
Grub_Bootloader/
├── bootloader.asm    # Main bootloader assembly code
├── bootloader.h      # Partition structure definitions
├── bootloader.ld     # Custom linker script for memory layout
├── Makefile          # Build automation
└── README.md         # This file
```

### File Descriptions

- **bootloader.asm**: The main bootloader code containing:
  - Entry point at `_start`
  - Print function for text output
  - Relocation logic
  - Partition table parsing (`getCHS`)
  - Disk read function (`diskread`)
  - Error handling

- **bootloader.h**: Defines the partition structure with fields for:
  - Bootable attribute
  - Starting CHS address
  - Partition type
  - Ending CHS address
  - LBA address
  - Number of sectors

- **bootloader.ld**: Linker script that defines memory regions:
  - Bootloader code at 0x7C00 (440 bytes)
  - Partition table at 0x7DBE (64 bytes)
  - Boot signature at 0x7DFE (2 bytes)

## How It Works

### Boot Process

1. **BIOS loads bootloader**: When the computer starts, BIOS reads the first sector (512 bytes) from the boot disk into memory at address 0x7C00

2. **Bootloader execution**: The bootloader begins execution at `_start`:
   - Sets up stack and segment registers
   - Checks if running from original load address (0x80 in DL register)
   - If at original address, relocates to 0x7800
   - After relocation, displays success message

3. **Partition detection**: The bootloader:
   - Waits for a key press
   - Scans the partition table for bootable partitions (attribute 0x80)
   - Extracts CHS (Cylinder-Head-Sector) information from the partition entry

4. **Disk read**: Uses BIOS INT 0x13 to read the boot sector from the partition

5. **Handoff**: Jumps to the loaded code at 0x7C00 to continue the boot process

### Memory Layout

```
0x7C00 - 0x7DB7: Bootloader code (440 bytes)
0x7DB8 - 0x7DBD: Reserved (6 bytes)
0x7DBE - 0x7DFD: Partition table (64 bytes, 4 entries × 16 bytes)
0x7DFE - 0x7DFF: Boot signature (0xAA55)
```

## Examples

### Example 1: Building from scratch

```bash
# Clone or navigate to the project directory
cd Grub_Bootloader

# Build the bootloader
make

# Verify the binary is exactly 512 bytes
ls -l bootloader
# Output should show: -rwxr-xr-x 1 user user 512 bootloader
```

### Example 2: Testing in QEMU with graphical output

```bash
# Run with graphical window instead of serial console
qemu-system-i386 -hda bootloader -m 512
```

### Example 3: Examining the binary

```bash
# View the raw binary in hex
xxd bootloader | head -n 32

# Check for the boot signature at the end
xxd bootloader | tail -n 2
# Should show: 00001f0: ... aa55
```

### Example 4: Manual assembly (without Makefile)

```bash
# Assemble
nasm -f elf bootloader.asm -o bootloader.o

# Link
ld -T bootloader.ld -m elf_i386 bootloader.o -o bootloader.elf

# Convert to binary
objcopy -I elf32-i386 -O binary bootloader.elf bootloader.bin

# Pad to 512 bytes
truncate -s %512 bootloader.bin

# Rename
mv bootloader.bin bootloader
```

### Partition Table Format

Each partition entry is 16 bytes:
- Byte 0: Bootable flag (0x80 = bootable, 0x00 = non-bootable)
- Bytes 1-3: Starting CHS address
- Byte 4: Partition type
- Bytes 5-7: Ending CHS address
- Bytes 8-11: Starting LBA
- Bytes 12-15: Total sectors

## Limitations

- Only supports MBR partition scheme (not GPT)
- Uses CHS addressing (legacy, not LBA)
- No filesystem support (reads raw sectors)
- No multiboot protocol support
- Fixed memory layout
- No advanced features like menu system or timeout

## Contributing

This is an educational project. Suggestions and improvements are welcome, especially those that help demonstrate bootloader concepts more clearly.

## Author

Created as an educational project to understand low-level system programming and boot process fundamentals.

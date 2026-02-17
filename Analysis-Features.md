# Analysis Features

Caspoon extracts a comprehensive set of information from executable files. This page explains what each feature detects and why it matters.

## File Information

### Architecture

**What it is:** The CPU architecture the binary is compiled for.

**Common values:**
- `x86` - 32-bit Intel/AMD
- `x86-64` / `x64` / `amd64` - 64-bit Intel/AMD
- `ARM` - ARM processors (mobile, embedded)
- `AArch64` / `ARM64` - 64-bit ARM
- `MIPS` - MIPS processors
- `PowerPC` / `PPC` - PowerPC architecture

**Why it matters:**
- Determines which system can run the binary
- Affects reverse engineering tools needed
- Indicates target platform (server, mobile, embedded)

**Example:**
```json
"arch": "x86-64"
```

### Bit Width

**What it is:** Whether the binary is 32-bit or 64-bit.

**Values:**
- `32` - 32-bit binary (4-byte pointers)
- `64` - 64-bit binary (8-byte pointers)

**Why it matters:**
- 64-bit binaries can use more memory
- Different calling conventions
- Security implications (address space)

**Example:**
```json
"bits": 64
```

### File Type

**What it is:** The executable format.

**Common values:**
- `ELF` - Executable and Linkable Format (Linux, BSD, Unix)
- `PE` / `PE32` / `PE32+` - Portable Executable (Windows)
- `Mach-O` - Mach Object (macOS, iOS)
- `COFF` - Common Object File Format

**Why it matters:**
- Determines parsing tools needed
- Indicates operating system
- Different security features per format

**Example:**
```json
"file_type": "ELF"
```

### Stripped Status

**What it is:** Whether debugging symbols have been removed.

**Values:**
- `true` - Symbols stripped (harder to reverse engineer)
- `false` - Symbols present (function names, variables visible)

**Why it matters:**
- Stripped binaries are harder to analyze
- No function names makes reverse engineering slower
- Release binaries are usually stripped

**Example:**
```json
"stripped": false
```

## Security Protections

### PIE (Position Independent Executable)

**What it is:** Whether the binary can be loaded at random memory addresses (ASLR).

**Values:**
- `full` - Full PIE, supports ASLR
- `partial` - DSO (Dynamic Shared Object), partial ASLR
- `none` - No PIE, fixed addresses

**Security impact:**
- **Full:** 🟢 Hard to exploit (addresses randomized)
- **Partial:** 🟡 Some protection (libraries randomized)
- **None:** 🔴 Easy to exploit (predictable addresses)

**Example:**
```json
"pie": "full"
```

**Exploitation context:**
- Without PIE, attackers know exact memory addresses
- With PIE, must leak addresses first
- Critical for modern exploit mitigation

### NX (No-Execute / DEP)

**What it is:** Whether the stack is marked non-executable.

**Values:**
- `true` - Stack is non-executable (NX enabled)
- `false` - Stack is executable (NX disabled)

**Security impact:**
- **True:** 🟢 Prevents code injection on stack
- **False:** 🔴 Classic buffer overflow exploitation possible

**Example:**
```json
"nx": true
```

**Exploitation context:**
- NX prevents simple shellcode injection
- Attackers must use ROP (Return-Oriented Programming)
- Also called "DEP" on Windows

### Stack Canary

**What it is:** Whether stack buffer overflow protection is enabled.

**Values:**
- `true` - Canary present (stack cookies)
- `false` - No canary

**Security impact:**
- **True:** 🟢 Detects stack buffer overflows
- **False:** 🔴 Stack overflows go undetected

**Example:**
```json
"canary": true
```

**How it works:**
- Random value placed before return address
- Checked on function return
- Corruption triggers abort

### RELRO (Relocation Read-Only)

**What it is:** Whether the Global Offset Table (GOT) is read-only.

**Values:**
- `full` - Full RELRO (GOT read-only after loading)
- `partial` - Partial RELRO (some relocations protected)
- `none` - No RELRO (GOT writable)

**Security impact:**
- **Full:** 🟢 Prevents GOT overwrite attacks
- **Partial:** 🟡 Some protection
- **None:** 🔴 GOT can be hijacked

**Example:**
```json
"relro": "full"
```

**Exploitation context:**
- Without RELRO, attackers can overwrite function pointers in GOT
- Full RELRO makes the GOT read-only
- Slight performance cost at startup

## Extracted Data

### Strings

**What it is:** Printable ASCII/Unicode strings found in the binary.

**Includes:**
- Hardcoded text
- Error messages
- File paths
- URLs and domains
- Debug strings
- Format strings

**Why it matters:**
- Find hardcoded credentials
- Discover functionality
- Identify libraries/frameworks
- Locate sensitive data

**Example:**
```json
"strings": [
  "Usage: program [options]",
  "/etc/config",
  "https://api.example.com",
  "Error: invalid input"
]
```

**What to look for:**
- **Credentials:** `password`, `apikey`, `token`, `secret`
- **Network:** `http://`, `https://`, domain names
- **Files:** `/etc/`, `/var/`, `C:\\`, `.conf`
- **Debug:** `DEBUG`, `TRACE`, `LOG`
- **SQL:** `SELECT`, `INSERT`, `UPDATE`

### Imports

**What it is:** Functions the binary calls from external libraries.

**Includes:**
- Standard library functions (libc, libm, etc.)
- System calls (wrapper functions)
- Third-party library functions

**Why it matters:**
- Reveals capabilities (network, file, crypto)
- Identifies vulnerabilities (unsafe functions)
- Shows dependencies

**Example:**
```json
"imports": [
  "malloc",
  "free",
  "printf",
  "socket",
  "connect"
]
```

**Common categories:**

**Network:**
- `socket`, `connect`, `send`, `recv`
- `bind`, `listen`, `accept`
- `getaddrinfo`, `gethostbyname`

**File I/O:**
- `open`, `read`, `write`, `close`
- `fopen`, `fread`, `fwrite`, `fclose`
- `stat`, `access`, `chmod`

**Process:**
- `fork`, `exec*`, `system`
- `pthread_create`, `clone`
- `kill`, `wait`, `waitpid`

**Cryptography:**
- `AES_*`, `RSA_*`, `SHA*`, `MD5*`
- `RAND_bytes`, `BN_*`
- `EVP_*` (OpenSSL envelope functions)

**Unsafe functions** 🔴:
- `gets`, `strcpy`, `strcat` (buffer overflows)
- `sprintf` (format string bugs)
- `system`, `popen` (command injection)

### Exports

**What it is:** Functions the binary provides to other programs.

**Includes:**
- Public API functions (libraries)
- Entry point (executables)
- Weak symbols
- Global variables

**Why it matters:**
- Identifies library interfaces
- Shows intended usage
- Reveals public API surface

**Example:**
```json
"exports": [
  "main",
  "init_library",
  "process_data",
  "cleanup"
]
```

**For libraries:**
- Shows intended API
- May reveal hidden functions

**For executables:**
- Usually just `main` and support functions
- Exported symbols may indicate special functionality

## Advanced Analysis (radare2)

### Functions

**What it is:** Disassembled functions with metadata.

**Includes:**
- Function name (or address if stripped)
- Entry address
- Size in bytes
- Basic blocks count
- Cyclomatic complexity
- Calls made/received

**Example:**
```json
{
  "name": "main",
  "address": "0x401000",
  "size": 256,
  "calls": ["printf", "malloc"]
}
```

**Use cases:**
- Navigate codebase
- Find interesting functions
- Analyze call graphs
- Estimate complexity

### Disassembly

**What it is:** Assembly code for specific functions.

**Includes:**
- Assembly instructions
- Addresses
- Operands
- Comments (if present)

**Why it matters:**
- Deep understanding of functionality
- Vulnerability research
- Algorithm analysis
- Obfuscation detection

**Use cases:**
- Reverse engineer algorithms
- Find security bugs
- Understand behavior
- Bypass protections

## Detection Capabilities Summary

| Category | What Caspoon Detects |
|----------|---------------------|
| **Architecture** | CPU type, bit-width, byte order |
| **Security** | PIE, NX, canary, RELRO, other hardening |
| **Symbols** | Stripped status, function names, variables |
| **Strings** | Hardcoded text, URLs, paths, credentials |
| **Dependencies** | Imported functions, required libraries |
| **Interface** | Exported functions, public API |
| **Code** | Functions, disassembly, control flow (via r2) |

## Use Cases by Feature

### Security Assessment
- **Protections** - Verify security hardening
- **Imports** - Find unsafe functions
- **Strings** - Discover sensitive data

### Malware Analysis
- **Strings** - Find C2 servers, file paths
- **Imports** - Identify capabilities
- **Functions** - Locate crypto, unpacking

### Reverse Engineering
- **Symbols** - Get function names
- **Disassembly** - Understand algorithms
- **Imports/Exports** - Map API surface

### Vulnerability Research
- **Protections** - Check exploit mitigations
- **Imports** - Find attack surface
- **Disassembly** - Locate bugs

### Forensics
- **Strings** - Extract embedded data
- **File Info** - Identify binary type
- **Imports** - Understand functionality

## External Tool Dependencies

| Feature | Required Tool | Fallback |
|---------|--------------|----------|
| File Type | `file` | Basic detection |
| Architecture | `file` | ELF parser (pyelftools) |
| Protections | `checksec` | Manual ELF parsing |
| Strings | `strings` | Built-in extractor |
| Functions/Disasm | `radare2` | None (skipped) |

## Next Steps

- **[Output Format](Output-Format)** - Complete JSON structure
- **[External Tools](External-Tools)** - What each tool provides
- **[Getting Started](Getting-Started)** - Usage examples
- **[TUI Guide](TUI-Guide)** - Explore results interactively

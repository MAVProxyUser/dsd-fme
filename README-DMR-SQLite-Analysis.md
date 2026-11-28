# DMR SQLite Analysis - RC4 Vulnerability Research

## Overview

SQLite3 logging implementation for DMR encryption analysis. Captures H-MI/C-MI pairs and AMBE frames to analyze fixed MI vulnerability in RC4/AES implementations.

## Background

DMR encryption uses RC4 with initialization vectors (IVs) derived from:
- **H-MI (Header MI)**: Present in PI (Privacy Indicator) headers at the start of transmissions
- **C-MI (Continuation MI)**: Present in PI headers throughout the transmission

### The Fixed MI Vulnerability

Technical analysis based on information from doriboni and DualTachyon on RadioReference forums:

Fixed H-MI values confirmed in testing:
- 0x12345678
- 0x6C8AB637

The vulnerability creates a Vigenère cipher equivalent because the fixed H-MI combined with predictable C-MI progression results in reused keystreams. The patched firmware uses OS timer ticks to seed the PRNG for proper MI randomization.

**Vulnerable firmware versions:**
- FM100B_V1.2.0.6_20250311.bin (found in v3.14 update)
- FM100B_V1.2.0.12_20250422.bin (found in DM-UV4R+Upgrade+250426.zip, previously in v3.15)

**Fixed version:**
- FM100B_V1.2.0.13_20250430.bin (found in v3.16 archive)

The critical insight is that **all MI values are fixed** across transmissions, making the encryption equivalent to a Vigenère cipher with a key as long as the message - a vulnerability that has been known for centuries.

### The Fixed MI Problem

The vulnerability exists because:
- Header MI (H-MI) values remain fixed for each radio
- Continuation MI (C-MI) values follow predictable LFSR progression (32 clock cycles per output)
- Each superframe position correlates to specific C-MI values
- The LFSR pattern is independent of call duration - short and long transmissions show identical patterns

When H-MI is fixed, the keystream becomes predictable across transmissions.

### The Attack Methodology

The attack is carried out in parallel on each superframe:
1. Collect 30+ different transmissions
2. Attack superframe #1 of all 30 transmissions in parallel
3. Attack superframe #2 of all 30 transmissions in parallel
4. Continue for all subsequent superframes

Since silences are randomly distributed during speech:
1. The computer automatically guesses silence locations in superframe #1
2. XOR with the encrypted data to find portions of the encryption stream
3. Compare with the other 29 instances of superframe #1
4. If no match, test silence at another location
5. Repeat for all superframes (#2, #3, #4...)

### Capture Requirements

Based on our analysis:
- **Minimum data**: ~1,000 correlations (H-MI/C-MI pairs)
- **Typical capture time**: 3-4 minutes of active transmission
- **Frame capture rate**: ~0.85 correlations/second during active transmission
- **Capture calculation**: 1,000 correlations ÷ 0.85/sec = ~20 minutes of radio activity
- **Actual capture**: 3-4 minutes due to intermittent PTT usage
- **Pattern convergence**: LFSR pattern stabilizes after ~200 correlations
- **Multiple radios**: Multiple radio IDs can be captured simultaneously without impact on analysis

The LFSR algorithm is well-known: polynomial x^32 + x^4 + x^2 + 1 with 32 clocks per output. This creates a deterministic sequence with period 2^32-1.

This vulnerability makes DMR encryption with fixed MI equivalent to a **Vigenère cipher** - a vulnerability known for centuries. Both RC4 and AES (128/256) implementations are affected when using fixed MI values.

## Modifications

### 1. Database Logging Infrastructure

Added SQLite3 support to log:
- DMR correlations (H-MI and C-MI pairs)
- AMBE frames associated with each C-MI
- Superframe tracking for proper temporal correlation
- Algorithm IDs and key IDs
- Slot and color code information

### 2. Modified Files

- **CMakeLists.txt**: Added SQLite3 dependency and linking
- **cmake/FindSQLite3.cmake**: CMake module to find SQLite3
- **src/db_logger.c/.h**: Core database logging functionality
- **include/sqlite_logger.h**: Header for SQLite logging functions
- **src/dmr_pi.c**: Modified to log PI header information
- **src/dmr_ms.c**: Modified to log mobile station AMBE frames
- **src/dmr_bs.c**: Modified to log base station AMBE frames
- **src/dsd_main.c**: Integration of database initialization/cleanup

### 3. Database Schema

The system creates timestamped databases (`dmr_capture_YYYYMMDD_HHMMSS.db`) with:

```sql
-- Correlations table
CREATE TABLE dmr_correlations (
    id INTEGER PRIMARY KEY,
    header_mi INTEGER,
    control_mi INTEGER, 
    slot INTEGER,
    algid INTEGER,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(header_mi, control_mi, slot)
);

-- Per C-MI tables (e.g., C_XXXXXXXX_S0)
CREATE TABLE 'C_XXXXXXXX_S0' (
    id INTEGER PRIMARY KEY,
    ambe_hex TEXT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    mi_full INTEGER,
    algid INTEGER,
    slot INTEGER,
    superframe_id INTEGER DEFAULT NULL
);

-- Superframe tracking
CREATE TABLE superframes (
    id INTEGER PRIMARY KEY,
    start_timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    slot INTEGER,
    color_code INTEGER,
    sync_type TEXT,
    h_mi INTEGER,
    c_mi INTEGER,
    frame_count INTEGER DEFAULT 0
);
```

## Analysis Tools

### 1. comprehensive_dmr_analysis.py

Main analysis script with GPU acceleration support:
- Loads all capture databases
- Merges data in memory using pandas
- Uses CuPy for GPU-accelerated pattern matching
- Analyzes LFSR progression patterns
- Finds beep patterns for known plaintext attacks
- Attempts RC4 decryption with various IV constructions
- Limited brute force key recovery

### 2. dmr_master_analysis.py

Builds a comprehensive model of C-MI evolution:
- Aggregates data from multiple captures
- Identifies LFSR interleaving patterns
- Predicts future C-MI values
- Tracks non-standard progressions

### 3. beep_pattern_finder.py

Identifies Call End Beep patterns:
- Finds repeated AMBE patterns at transmission ends
- Analyzes timing gaps
- Calculates pattern similarity using Hamming distance
- Correlates with LFSR predictions

## Key Findings

### Final Dataset Statistics
- **Total correlations**: 1,348
- **Total AMBE frames**: 31,533
- **Unique C-MI values**: 545
- **Unique H-MI values**: 1 (0x6C8AB637)
- **Database files**: 6

### LFSR Analysis
C-MI progression analysis from 1,348 correlations:
- **+1 jump**: 31.0%
- **-1 jump**: 21.6%
- **+2 jump**: 18.9%
- **+3 jump**: 12.8%
- **-2 jump**: 8.1%
- **+4 jump**: 5.9%
- **Other**: 2.2%

Polynomial: x^32 + x^4 + x^2 + 1

### Technical Findings
1. **Fixed H-MI**: 0x6C8AB637 across all captures
2. **C-MI Progression**: LFSR-based with predictable patterns (32 clock cycles per MI)
3. **Known Plaintext**: AMBE frames with 0x02 prefix (beeps)
4. **Prediction Success**: Model correctly predicted C-MI 0xB1066DD0
5. **Attack Vector**: Vigenère cipher equivalent due to keystream reuse
6. **LFSR Independence**: Jump patterns remain consistent regardless of call duration
   - Chi-square test: p=0.21 (no significant difference)
   - Correlation coefficient: 0.058 (virtually no correlation)

## Attack Implementation

Our SQLite logging framework implements the parallel attack methodology:

1. **Data Collection**: Capture multiple DMR transmissions with timestamped databases
2. **Superframe Correlation**: Group encrypted frames by superframe number
3. **Parallel Analysis**: Attack all instances of each superframe simultaneously
4. **Silence Detection**: Automatically identify potential silence locations
5. **Keystream Recovery**: XOR operations reveal portions of the encryption stream
6. **Pattern Matching**: Compare recovered keystreams across multiple transmissions

### LFSR Prediction Validation

The analysis successfully predicted future C-MI values:
- Last captured C-MI: 0x9F3B1ACF
- Predicted next: 0xB1066DD0 
- **Result**: Prediction matched actual captured value

This validates our LFSR model and confirms the vulnerability can be exploited for real-time decryption.

## Real-Time Feasibility

A common objection is that exploiting these weaknesses is too CPU-intensive to do anywhere near real time. Measurement shows the opposite.

**Decryption is a per-frame XOR.** Once a key or keystream is recovered, decrypting a call costs almost nothing. Timed on a single core (Apple M4 Max, pure Python; the DMR voice budget is 360 ms per superframe of 18 voice frames):

| Operation (per 360 ms superframe) | Cost | vs. real-time budget |
|---|---|---|
| AES-128 / AES-256 keystream + XOR + MI step | ~94 µs | ~3,800x faster than real time |
| RC4 keystream + XOR + MI step | ~104 µs | ~3,400x faster |
| XOR only (keystream/mask already held) | ~64 µs | ~5,600x faster |

**40-bit RC4 key recovery was minutes, not hours.** Using a known-plaintext oracle (silence / call-start frames), a brute force over the 2^32 block containing the real key searched 4.29 billion candidates in 270 s (~4.5 minutes) on one laptop and returned exactly one survivor - the key. The full 2^40 space is ~19 h single-threaded worst case (~9.5 h average), and the search is embarrassingly parallel, so GPUs or multiple cores reduce even that to minutes.

**AES key recovery is never attempted.** The AES weakness is passive: the repeating MI causes keystream reuse, exploited by lookup, with no per-call computation.

Conclusion: "too CPU-intensive for real time" is false. Decryption runs thousands of times faster than real time, AES exploitation is passive, and even the one-time RC4 key search completed in minutes on commodity hardware.

## Affected Algorithms

The over-the-air ALGOID selects the cipher. The two failure modes - the repeating IV (MI) versus a cipher's own intrinsic weakness - affect them differently:

| Mode / ALGOID | Uses the MI as IV? | Hit by the repeating-IV flaw? | Its own weakness (IV-independent) |
|---|---|---|---|
| AES-128 (0x24) | Yes | **Yes - and it is the only flaw** | None (AES unbroken; no key recovered) |
| AES-256 (0x25) | Yes | **Yes - its only flaw** | None |
| ARC4-40 / "EP" (0x21) | Yes | Yes, reuse applies | Fatal on its own: 40-bit key brute-forced from one call |
| DES (listed ALGOID; not confirmed implemented) | Yes | Yes, would apply | Fatal on its own: 56-bit key, brute-forceable regardless of IV |
| Static "basic" (scramble register; not an ALGOID) | No IV by design | n/a - the degenerate extreme (one fixed mask) | 16-bit scramble, no IV |
| "Custom" (fixed 49-bit mask; not an ALGOID) | No MI by design | n/a - fixed mask = total reuse | mask derived from 4 key bytes; recovering it reveals the key |

Key points:
- **AES-128/256 are undermined purely by the IV.** Give them a proper random IV and they are secure; the repeating MI is their entire vulnerability.
- **ARC4-40 and DES fall on their own short key** regardless of the IV. The weak IV does not shrink the key space (same ~2^40 / ~2^55 search against a known MI), but it makes the known-plaintext crib cheaper and more reliable, lets precomputation be reused across the small MI set, and makes the payoff total: one recovered key decrypts all past and future traffic under it.
- **Static and Custom have no IV at all** - a design weakness, and the worst case.

### Cipher Modes - what this research covers (keystream), and what it does not (ECB)

AES and DES are block ciphers, so a fair question is whether this is ECB and the
"two-time pad" framing is wrong. The answer depends on the mode, and in DMR the AES mode
**branches on whether a Message Indicator (MI / IV) is present**:

- **MI present (`mi != 0`) -> OFB (keystream).** AES runs in output-feedback: the MI is
  the IV, AES produces a keystream, and that keystream is XOR-ed with the payload. A
  *fixed or repeating* MI then reuses the keystream - a classic two-time pad
  (`C1 XOR C2 = P1 XOR P2`). **This is the case this research measures.**
- **No MI (`mi == 0`) -> ECB.** With no IV, AES runs per block in ECB ("CCR without an
  IV" in the dsd-fme source). ECB has its own, *different* weaknesses (deterministic,
  no diffusion, identical plaintext blocks -> identical ciphertext) - it is **not** an
  IV-reuse / two-time-pad problem, and this research does not analyze it.

The ciphers this research actually exercised are all keystream-mode, XOR-ed with the
49-bit vocoder bits:

| ALGOID / cipher | Mode | How it is applied |
|---|---|---|
| AES-128/256 (0x24/0x25), MI present | **OFB** | MI as IV; AES keystream; keystream XOR payload |
| DES / TDEA | keystream output | MI-seeded keystream; XOR payload |
| ARC4-40 / "EP" (0x21) | RC4 stream | keystream XOR payload |

Evidence in the dsd-fme decoder: `aes_ofb_keystream_output()` loads the MI into the OFB
input register and returns an AES keystream, which the voice path XORs with the payload;
DES/TDEA use `des_multi_keystream_output()` / `tdea_multi_keystream_output()`; ARC4 uses
`rc4_voice_decrypt()` (straight XOR). A 49-bit *voice* frame also cannot be ECB-encrypted
cleanly (ECB needs whole 64/128-bit blocks), which is why voice uses keystream modes;
ECB appears on the byte-aligned *data/PDU* path and in the no-MI case above.

**Out of scope: vendor "Advanced Privacy" (AES-ECB).** Several radios add a proprietary
AP layer - **TYT PC4, Baofeng PC5, Retevis RC2** (current dsd-fme `-!` / `-+` / `-@`) -
implemented as **AES in ECB** via `aes_ecb_bytewise_payload_crypt()` (called from
`dmr_block.c`). These are genuine block-cipher-in-ECB schemes, a separate problem from
the MI/IV-reuse flaw above, and this research did not test them. The standalone tooling
and this analysis were built on an earlier dsd-fme snapshot that predates the AP/ECB
support, so those paths are not present in the companion decoder tree here.

### Worked example: the "crack PC4, win 1 bitcoin" challenge

A long-running bounty - a ~3,000-frame `.amb` DMR voice capture dated 2015, "crack this
PC4 cipher and win 1 bitcoin, all the information is in the conversation" - is a clean
illustration of the boundary above, and of why it has gone unclaimed for ~10 years.

PC4 is TYT "Advanced Privacy," i.e. **AES in ECB** - the out-of-scope mode, not the
keystream/OFB case this research breaks. The capture even carries ECB's signature in the
clear: of its 3,003 encrypted vocoder frames, **963 are byte-for-byte duplicates of
another frame** (one repeats 27x, others 15-22x). Deterministic, IV-less encryption maps
identical plaintext (silence, held tones) to identical ciphertext - that is the ECB
fingerprint, and it confirms there is no MI / IV in play.

That same fingerprint is also the limit of what you get for free. It leaks the *shape* of
the call (where silence sits, where frames repeat) but **not the plaintext** - pattern is
not content. With no IV there is no keystream to reuse and no two-time pad to cancel, so
none of the attacks in this document apply. Recovering the audio requires the AES key
itself (AES-128/256; brute force is 2^128 at best, i.e. infeasible), and ECB offers no
shortcut to it.

So the only realistic path to this bounty is **not a cipher break** but an implementation
weakness - a weak, default, or short key derivation in the radio firmware, or a leaked
key - which is a very different claim from "DMR enhanced encryption is broken." The
challenge standing unclaimed is consistent with this research rather than a counterexample
to it: the IV-reuse flaw that makes RC4-40 and AES-OFB fall is exactly the flaw AES-ECB
does not have.

## Cleartext Recovery Beyond Silence

A common belief is that these attacks only work because of silence frames, so a radio that does not send them is safe. That is false. Only the 49 vocoder bits per frame are encrypted; any predictable bit yields the matching keystream bit (C = P XOR K). Measured known-plaintext sources, ranked by keystream information per 49-bit frame:

| Source | Info/frame | Availability |
|---|---|---|
| Call-start frames (first 60 ms of every call) | ~45 | every call, known position |
| Tone/DTMF frame, tone identified | ~37 | when tones are sent |
| Tone/DTMF frame, tone unknown | ~18 | when tones are sent |
| Silence crib on a no-MI radio | 14 (covers every frame) | once |
| Silence frames (fixed bits) | ~12 | where silence frames exist |
| Quiet-voice frames | ~8 | pauses |
| Call-end tail | ~7 | every call, known position |
| Repeated phrase | ~5 | if content repeats |
| Per-bit bias (blind majority) | ~5 | every frame |

Call-start and tone frames are far stronger per frame than silence and use no silence at all. This was confirmed by comparing two radios on identical clear audio:

| Radio | Frames | Silence frames | Per-bit blind leak |
|---|---|---|---|
| Silence-heavy radio | 1044 | 593 (57%) | 4.8 bits/frame |
| No-silence radio | 792 | **0 (0%)** | **1.7 bits/frame** |

The no-silence radio sends zero silence-code frames - a genuinely better design choice - yet still leaks ~1.7 keystream bits from every frame (~1,300 bits over an 800-frame call), plus whatever call-start/tone/repeat cribs apply. **"No silence frames" is not safety.** The real precondition is IV (MI) reuse, not the presence of silence. Each source above is backed by an asserting unit test.

Encrypted data (SMS/GPS/LRRP) is not separately measured here from live traffic, but the SoC documentation states data uses the same enhanced encryption as voice, and DMR layer-2 addresses travel in the clear - so a data block whose header repeats those addresses plus fixed protocol fields is known plaintext by the same rule.

## Vendor Confirmation

The reverse-engineered scheme matches the SoC vendor's own documentation (the HR-C7000 baseband user guide used by this radio family). The guide documents enhanced voice/data encryption keyed by an algorithm ID (ARC4/AES/DES), a key index, and an initial vector transmitted in the clear - exactly the model here. Critically, the guide specifies the IV's format, transport and per-superframe update but **never requires the IV to be random or unique**, and gives no reference RNG and no warning about IV reuse. So the weak-IV behavior is an implementation choice left to each firmware, not something the hardware forces.

A second, unrelated firmware built on the same SoC was found to contain the identical weak PRNG (an unseeded linear congruential `rand()` seeded to 1, deterministic from power-on) - but it uses that generator only for protocol backoff timing, not to derive the IV. So the weak primitive is systemic to the firmware family, and it becomes the encryption vulnerability only when a firmware wires that generator into the IV.

## Building

```bash
# Install dependencies
sudo apt-get install libsqlite3-dev

# Build with SQLite support
cd build
cmake ..
make -j$(nproc)
```

## Usage

```bash
# Capture DMR transmissions with SQLite logging
./dsd-fme -i rtl:0:145.125M:40 -fs -Z

# Analyze captured data
python3 comprehensive_dmr_analysis.py

# View specific database
sqlite3 dmr_capture_20250517_013614.db ".tables"
```

## Decoder Instrumentation (dsd-fme integration)

The capture and known-plaintext data above is produced by research hooks added to the
dsd-fme decoder in this fork. These are decoder-side changes and live here (not in the
standalone key-finder repo):

- **SQLite logging (`-Z`, `src/db_logger.c`).** Writes H-MI/C-MI correlations and raw
  49-bit AMBE voice frames to a per-session SQLite database for offline analysis (see
  the Usage section above).
- **Plaintext/ciphertext frame dump (`DSD_DUMP_PLAIN`, `src/dsd_mbe.c`).** When the
  environment variable `DSD_DUMP_PLAIN` is set to a filename, each 49-bit AMBE frame is
  appended (one line of 49 `0`/`1` characters) *after* any decryption step. Run with a
  key to capture plaintext; run without a key (the cipher branches are skipped) to
  capture ciphertext. The bit representation is identical either way, so the per-frame
  keystream recovers exactly as `K = C XOR P`.

  ```bash
  DSD_DUMP_PLAIN=plain.bits  ./dsd-fme -i capture.wav -fs   # with key -> plaintext
  DSD_DUMP_PLAIN=cipher.bits ./dsd-fme -i capture.wav -fs   # no key   -> ciphertext
  ```

- **macOS build support (`include/dsd.h`, `include/sqlite_logger.h`).** The Linux-only
  OSS `<sys/soundcard.h>` include is guarded out on macOS and its ioctl constants
  stubbed as no-ops (the `/dev/dsp` path is never reached on this platform), and the
  `sqlite_logger.h` header guard is closed, so the tree builds on macOS for analysis.
- **Removed `src/db_logger_complete_frames.c`** from the build (superseded by
  `db_logger.c`); the source is parked at the repo root as
  `db_logger_complete_frames.c.unused` for reference.

## Hardware Setup

Testing was conducted on:
- NVIDIA Jetson AGX Xavier Developer Kit (ARM64) with CUDA 11.4
- RTL-SDR devices for signal reception
- Two test radios (IDs 1234 and 6969) with Call End Beep enabled
- Ubuntu 20.04 (JetPack 5.1.2)

## GPU Acceleration

The analysis scripts support GPU acceleration via:
- CuPy for CUDA-based numpy operations
- Numba for JIT compilation
- Optimized for Jetson platform

## Future Work

1. Implement full RC4 key recovery
2. Add support for other encryption algorithms (AES, DES)
3. Real-time decryption capability
4. Integration with monitoring systems

## Security Note

This research demonstrates a cryptographic vulnerability in DMR radios using fixed MI values. The vulnerability affects both RC4 and AES implementations. Fixed MI values create a Vigenère cipher equivalent, allowing parallel cryptanalysis across multiple transmissions. The LFSR-based C-MI progression is deterministic and independent of transmission duration, making all communications equally vulnerable. The only mitigation is to use radios with properly randomized MI values.

## Author

This analysis framework was developed as part of research into DMR encryption vulnerabilities.

## References

- DMR Encryption Technical Specification
- RC4 Cryptanalysis Papers
- LFSR Theory and Implementation
- Digital Speech Decoder (DSD) Documentation
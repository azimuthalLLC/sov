<div align="center">
<pre>
,adPPYba,   ,adPPYba,   8b       d8
I8[    ""  a8"     "8a  `8b     d8'
 `"Y8ba,   8b       d8   `8b   d8'
aa    ]8I  "8a,   ,a8"    `8b,d8'
`"YbbdP"'   `"YbbdP"'       "8"
</pre>
</div>

<p align="center">
  <a href="https://github.com/azimuthinc/sov/actions/workflows/build.yml">
    <img src="https://github.com/azimuthinc/sov/actions/workflows/build.yml/badge.svg" alt="Build">
  </a>
  <img src="https://img.shields.io/badge/ISO%20Version%20-1.5.1-blue?logo=" alt="ISO Version : 1.5.1">
  <a href="https://github.com/azimuthalLLC/sov/releases/tag/AzimuthDEV">
    <img src="https://img.shields.io/badge/Releases-Version%3A%200.0.1-brightgreen?logo=Github" alt="Releases: Version: 0.0.2">
  </a>
</p>

<div align="center">
  <p><strong>sov (Sercure Object Variable)</strong> is an Format for the <strong>Flipper Zero</strong> that encrypts <code>.nfc | .rfid | .ir | .picopass</code> files using AES-256-GCM and a session key that is stored in RAM</p>
</div>

<div align="center">
  <p>This protects you from a person having your Micro-SD card and reading the RAW data of it. Because the Flipper Zero isnt encrypted all the data is readable. <code>.sov</code> Protects your important files <code>.nfc | .rfid | .ir | .picopass</code> from being copied and read.</p>
</div>

<div align="center">
  <p>On a PC if a user tries to open the <code>.sov</code> it will look like this in notepad:</p>
</div>


<div align="center">
<pre>
SOV1

00 00 00 00 00
00 00 00 00 00
00 00 00 00 00
</pre>
</div>

# How It Works

<div align="center">
  <p><strong>First run</strong>: choose a PIN. A random 256-bit session key is generated and stored wrapped (PIN ~ PBKDF2 ~ Flipper device unique enclave key ~ AES-GCM) in <code>aes.key</code>.</p>
</div>

<div align="center">
  <p><strong>Encrypt a file</strong>: pick a file on the SD card; SOV seals it as <code>&lt;random&gt;.sov</code> and offers to delete the plaintext original. Real names live only in an encrypted index <code>(aes.idx)</code>.</p>

<div align="center">
  <p><strong>Files</strong>: browse by real name; rename or delete. Export writes plaintext back to the SD card and always asks first.</p>
</div>


The session key exists only in RAM, and auto-locks after idle.

Data lives in `/ext/apps_data/sov/`. Format: [docs/FORMAT.md](docs/FORMAT.md).

## Build

```
pip install ufbt
ufbt            
ufbt launch    
```

Crypto calls marked `[HAL]` in `lib/sov_crypto.c` may need small edits for your firmware.

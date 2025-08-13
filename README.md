# Huffman Coding File Compression

A C++ implementation of the Huffman coding algorithm for lossless text file compression and decompression.

## Project Overview

This project implements Huffman coding, a greedy algorithm used for data compression that assigns variable-length codes to characters based on their frequency. More frequent characters get shorter codes, resulting in efficient compression.

## Files

- **encoder.cpp** - Compresses text files into binary `.huf` format
- **decoder.cpp** - Decompresses `.huf` files back to original text

## How It Works

1. **Encoding Process:**
   - Reads input text file
   - Calculates character frequencies
   - Builds Huffman tree using priority queue
   - Generates optimal binary codes
   - Compresses text and saves as `.huf` file

2. **Decoding Process:**
   - Reads compressed `.huf` file
   - Reconstructs Huffman tree from stored data
   - Decodes binary data back to original text
   - Saves decompressed text file

## Usage

### Compile
```bash
g++ -o encoder encoder.cpp
g++ -o decoder decoder.cpp
```

### Compress a file
```bash
./encoder
# Enter path to your text file when prompted
```

### Decompress a file
```bash
./decoder
# Enter path to the .huf file when prompted
```

## Features

- Lossless compression and decompression
- Automatic output file naming
- Compression statistics display
- Error handling and validation
- Binary file format for efficient storage

## Example

Input: `sample.txt` → Compressed: `sample_compressed.huf` → Decompressed: `sample_compressed_decompressed.txt`

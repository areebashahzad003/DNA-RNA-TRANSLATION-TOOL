ExPASy-Style Bioinformatics Web App:

A web-based bioinformatics tool for translating DNA/RNA sequences into protein sequences across all reading frames, with built-in Open Reading Frame (ORF) detection and visualization.
Inspired by platforms like ExPASy, this project combines biological computation with an interactive UI for real-time sequence analysis.

Features:
Automatic DNA → RNA transcription
Translation across 6 reading frames (3 forward + 3 reverse)
ORF detection & highlighting (start/stop codons)
Upload and parse FASTA files
Configurable:
Output formats
Strand selection (forward/reverse)
Genetic codes (UI-ready)
Fast, real-time browser-based results
Clean, ExPASy-style interface

How It Works:
Input Handling
Paste sequence or upload FASTA file
Sequence Cleaning
Removes invalid characters and normalizes input
Transcription
DNA is automatically converted to RNA
ORF Detection
Start codon: AUG
Stop codons: UAA, UAG, UGA
Highlighted directly in output
Translation Engine
Generates protein sequences for:
3 forward frames
3 reverse complement frames

Visualization:
Displays structured, frame-by-frame results with highlighted ORFs

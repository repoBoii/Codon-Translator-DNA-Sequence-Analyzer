# Codon Translator & DNA Sequence Analyzer

**M.Sc. Bioinformatics – C Programming Mini Project**

## About the Project

The Codon Translator & DNA Sequence Analyzer is a console-based application developed using the C programming language. It is designed to perform basic DNA sequence analysis and translation.

The program accepts DNA sequences in FASTA format, extracts nucleotide information, and provides different analysis options through a menu-driven interface.

This project demonstrates the application of C programming concepts in bioinformatics.

## Features

The program provides the following functionalities:

1. **FASTA Input and DNA Validation**
   - Accepts FASTA-formatted DNA sequences.
   - Removes the FASTA header.
   - Converts lowercase nucleotides into uppercase.
   - Extracts A, T, G and C nucleotides.

2. **Sequence Information**
   - Displays the DNA sequence.
   - Calculates sequence length.
   - Displays the number of complete codons.

3. **Nucleotide Analysis**
   - Counts individual nucleotides (A, T, G and C).
   - Calculates the percentage of each nucleotide.

4. **Codon Display**
   - Divides the DNA sequence into groups of three nucleotides.

5. **Start and Stop Codon Detection**
   - Identifies ATG start codons.
   - Detects TAA, TAG and TGA stop codons.
   - Displays their positions in the sequence.

6. **DNA to Protein Translation**
   - Converts DNA codons into their corresponding amino acids.
   - Uses the standard genetic code.

## Technologies Used

- Programming Language: C
- Header Files: `stdio.h`, `string.h`, `ctype.h`
- Compiler: GCC
- Biological Data Source: NCBI Nucleotide Database

## How to Run

**Step 1: Clone the repository**

```bash
git clone https://github.com/repoBoii/Codon-Translator-DNA-Sequence-Analyzer.git
```

**Step 2: Open the project folder**

```bash
cd Codon-Translator-DNA-Sequence-Analyzer
```

**Step 3: Compile the program**

```bash
gcc main.c -o dna_analyzer
```

**Step 4: Run the program**

For Windows:

```bash
.\dna_analyzer.exe
```

For Linux/macOS:

```bash
./dna_analyzer
```

## How to Use

1. Run the program.
2. Paste a FASTA-formatted DNA sequence from NCBI.
3. Press ENTER on an empty line after pasting the sequence.
4. Select an option from the main menu.
5. View the corresponding analysis results.
6. Select option 6 to exit the program.

## Project Structure

```text
Codon-Translator-DNA-Sequence-Analyzer/
│
├── main.c
├── README.md
└── Project_Report.pdf
```

## Project Team

This project was developed collaboratively by four members.

| Team Member | Contribution |
|---|---|
| Member 1 | FASTA Input, DNA Validation and Sequence Information |
| Member 2 | Nucleotide Count and Percentage |
| Member 3 | Codon Display and Start/Stop Codon Detection |
| Member 4 | DNA to Protein Translation |

All members contributed to the integration of their respective modules into the final program.

## Limitations

- The program uses a fixed-size DNA sequence array.
- Only the first FASTA header line is skipped.
- DNA translation is performed in the first reading frame.
- Start and stop codons are searched at every sequence position.

## Future Enhancements

- Support for larger DNA sequences using dynamic memory allocation.
- Reading FASTA sequences directly from files.
- Translation in all six reading frames.
- Open Reading Frame (ORF) detection.
- GC content and reverse complement analysis.

## Project Report

The detailed project report, including system design, implementation, testing and results, is available in this repository as `Project_Report.pdf`.

---

**Academic Project | M.Sc. Bioinformatics | JIIT Noida**

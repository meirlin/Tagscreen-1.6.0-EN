# TagScreen 1.6.0 — English edition

Local tag generation and computational screening for RT-qPCR.
Bowtie 1 / BLAST+ sequence specificity, Primer3 thermodynamics, additional
Biopython diagnostics, Tm matching and structure analysis.
Computational screening does not replace experimental validation.

## Start

- Windows: WSL2 with Ubuntu, Python 3 and internet access for initial
  dependency installation are required. Extract the entire archive and open
  `START_TAGSCREEN.vbs`.
- Linux/WSL: run `bash start.sh` from the project directory.
- The existing engine setup checks or installs dependencies on first analysis.
  Demo mode uses synthetic data.
- Use **Shut down** after calculation finishes. Closing the browser tab
  does not itself stop an active calculation.

## References: no JSON required for first use

1. Download the hg38 genome, GENCODE transcriptome (all transcripts) and
   NCBI UniVec as FASTA or FASTA.gz. Links are provided in the application.
2. Select **First connection — select three FASTA files** and provide paths
   and release/download dates. Click **Check files**.
3. Enter tags and gene-specific primers if needed, and start analysis.
   TagScreen builds Bowtie 1 and BLAST indexes automatically inside
   `_internal/cache/v1_<SHA-256>`. Indexes can occupy substantial disk space.
4. Subsequent runs with the same FASTA files and cache directory reuse
   the indexes. Keep the cache if you want to avoid rebuilding them.

`indexes.json` is only for reusing indexes already built separately.
Copy `input/indexes.example.json` to `input/indexes.json` and replace the paths.
Fields: `fasta` — FASTA; `bowtie` — Bowtie **1** index prefix;
`blast` — nucleotide BLAST database prefix. Do not include .ebwt/.nin suffixes.
FASTA and both indexes must describe the same sequences and identifiers.
Select this JSON in the existing-index mode. If you have only FASTA files,
there is no need to create this JSON manually.

## Results and reproducibility

Each finished run contains its own folder under `RESULTS/` with TSV and
FASTA files, an HTML report, specificity and structure summaries, manifest
and log. BLAST HSPs are retained for tags that pass numeric thresholds.
Temporary files are cleaned after verified export.
The scientific engine (1.5.6) is unchanged. Read
[`METHODS.md`](_internal/engine/METHODS.md) for methods and field definitions.
The interface and exported HTML report are English; legacy raw engine logs
and low-level internal messages may still be bilingual or Russian.

## Rabbit Radio

Three built-in credited tracks; additional local audio files (MP3, OGG, WAV,
or other browser-supported formats) can be selected. Local files are played
by the browser, never uploaded to the server or copied to the application
folder. Playback is user-initiated. See [CREDITS](_internal/media/CREDITS.txt).

## GitHub preparation

The source distribution contains no reference databases, indexes, results,
private paths or user sequences. `settings.ini` and empty FASTAs are created
on first launch; `settings.example.ini` provides defaults.
Do not commit local data (see .gitignore). Before making the repository
public, choose a code license and confirm permissions to redistribute the
music and artwork separately. Author credits are not a license grant.
See [NOTICE.md](NOTICE.md).

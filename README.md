# FrameSequence v0.1.0

Audit numbered VFX image sequences against an explicitly declared inclusive frame range, without changing images or guessing missing frames.

## Run

Python 3.10+; optional local FFmpeg on PATH is necessary for actual decode validation. No Python runtime dependencies. From this checkout:

```bash
python -m framesequence audit ./renders --start 1001 --end 1120 --prefix shot. --output sequence.json
python -m framesequence audit ./renders --start 1001 --end 1120 --prefix shot. --output sequence.csv --sha256-manifest checksums.json
```

The final decimal run before the last extension is the zero-or-positive frame index (e.g. `shot.01001.exr`). Both ends of the range are included; expected count is end − start + 1. No inferred start, end, or frame count. Maximum 100,000 expected indexes per audit. Use optional prefix (casefold/NFC-normalized comparison) to separate sequences; without it all numbered entries in the immediate directory are audited, and differing prefixes inside the expected range prevent a healthy single-sequence verdict. Subdirectories are not scanned. A name such as `shot.1001.png` and `shot.01001.exr` refers to duplicate index 1001, not two sequential frames.

Output JSON or CSV to a new file outside the input folder, or omit `--output` to write stdout. `--format` can choose JSON/CSV explicitly. `--sha256` hashes each readable in-range regular file, including files whose decode failed or type is unsupported; `--sha256-manifest NEW.json` also writes a separate manifest with statuses, hashes, and null where unavailable. Hashes identify exact file bytes, not image quality. Import CSV path/name columns as plain text, not spreadsheet formulas.

### What is checked

- Missing indexes, duplicate index variants and numbered files outside the declared range. Out-of-range entries are reported but not decoded, and do not invalidate a deliberately audited subset.
- Each in-range matching PNG: signature, chunks/CRC, valid IHDR, IDAT/IEND structure and exactly one clean FFmpeg-decoded image. Animated PNG is explicitly unsupported. Trailing bytes fail the standalone-frame structural check.
- Each in-range supported flat single-part EXR: magic/version, header structure, channel sample layout, data/display windows, and actual clean FFmpeg decode. Only simple RGB(A) or Y(A), 1x1 sampled channels are permitted; actual decoder capability determines success. Deep, multipart, extra/layered/AOV, and subsampled variants are explicitly unsupported rather than silently treating only part of the image as verified.
- Decoded dimensions and pixel format, plus stored PNG color type/bit depth or EXR channels/sample types and windows. Groups report inconsistent geometry/layout without guessing which one is correct. Width variations in index numbering are reported.
- Links/reparse points, non-regular numbered entries, unreadable and unsupported files are never counted as successfully decoded. Missing FFmpeg or specific decoder is explicit. Any decoder error/warning/timeout holds that frame.
- Stable file-stat checks before/after inspection/hash and repeated matching-directory inventory. A changed sequence holds the whole verdict. Keep sources idle; this is not resistant to a hostile local process racing path operations.

`healthy_expected_range` is true only if all declared indices are uniquely present, cleanly decoded, have one dimension group and one pixel-layout group, share one exact prefix, and the scan remained stable. The report separately shows present index count, decoded OK file count, unique decoded OK index count, missing indices, duplicate filenames and out-of-range indexes.

Exit code 0 = healthy expected range; 2 = completed audit with issues/holds; 1 = invalid request or report failure; 130 = interruption.

## Limits

Read-only structural/decode/inventory checks, not visual QC, artistic color management, source-image equality, or all-channel OpenEXR validation. FFmpeg EXR decode compatibility varies by compression and build; a decode failure does not prove corruption if the variant is unsupported. PNG CRC and full decoder readback validate substantially more than filenames alone. No frame renumbering, edits, replacements, fill, render, deletion, GUI, live NLE integration or network service. A mounted cloud drive may download files when read. Decode timeout defaults to 60 seconds per image (configurable 1–3600). Local physical-media and professional EXR workflows need further testing.

## Testing

```bash
python -m unittest discover -s tests -v
```

Tests generate tiny synthetic PNG and OpenEXR stills with FFmpeg. Windows/Linux CI workflow included; hosted execution is not claimed from local tests.

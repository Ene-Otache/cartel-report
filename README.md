## EFCC Cartel USB — Digital Forensic Examination

A 24-hour DFIR CTF assignment: forensic examination of a USB storage device 
image (`cartel.img`), evaluating the suspect's claim that the device 
"only contains personal photographs."

## Contents
- `Cartel_Forensic_Examination_Report.pdf` — full examination report covering 
  evidence verification, initial triage, evidence discovery, deleted data 
  recovery, and timeline reconstruction
- `recovered_files/` — files recovered via forensic carving (2 JPEGs, 
  1 Word document)

## Tools Used
SIFT Workstation, The Sleuth Kit (md5sum, sha256sum, file, mmls, fsstat), 
Autopsy 4.23.1 (Hash Lookup, Extension Mismatch Detector, Picture Analyzer, 
Keyword Search, PhotoRec Carver)

## Summary of Findings
The evidence did not fully support the suspect's claim. While two genuine 
personal photographs were recovered, the device also contained non-photographic 
text and document files, an image containing an embedded email address, and 
large regions of unallocated space with repeating text patterns consistent 
with data wiping — indicating deliberate deletion of additional content prior 
to seizure.

## Disclaimer
This examination was conducted as part of academic coursework. Findings are 
based solely on the provided forensic image and do not constitute a 
determination of guilt or innocence.

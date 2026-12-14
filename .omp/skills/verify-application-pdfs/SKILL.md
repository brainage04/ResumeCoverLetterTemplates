---
name: verify-application-pdfs
description: Verify ResumeCoverLetterTemplates with pdfLaTeX after changes to resume sections, letter greeting, contact links.
---

# Verify ResumeCoverLetterTemplates

## Doctor

From the checkout root, run `command -v pdflatex pdfinfo pdftotext && test -f resume/Anonymous-Resume-Template.tex && test -f cover_letter/Anonymous-Cover-Letter-Template.tex` first and after any surprise. Stop on failure. Use a fresh output directory for each run.

## Launch

Run in Bash from a disposable checkout. Keep runs serial in this checkout.

```bash
set -euo pipefail
mkdir -p "$HOME/agent-work/ResumeCoverLetterTemplates/verify"
out=$(mktemp -d "$HOME/agent-work/ResumeCoverLetterTemplates/verify/application-pdfs.XXXXXX")
echo "$out"
(
set -x
command -v pdflatex pdfinfo pdftotext && test -f resume/Anonymous-Resume-Template.tex && test -f cover_letter/Anonymous-Cover-Letter-Template.tex
for src in cover_letter/Anonymous-Cover-Letter-Template.tex resume/Anonymous-Resume-Template.tex; do
  pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory="$out" "$src"
  pdf="$out/$(basename "$src" .tex).pdf"
  pdfinfo "$pdf" | grep -E '^(Pages|Title):'
  pdftotext -layout "$pdf" - >"$pdf.txt"
  grep -F 'Candidate Name' "$pdf.txt"
  case "$src" in
    resume/*)
      pdfinfo "$pdf" | grep -E '^Title:[[:space:]]+Resume$'
      grep -A1 'Referees' "$pdf.txt" | grep -F 'Available on request.'
      ;;
    cover_letter/*)
      pdfinfo "$pdf" | grep -E '^Title:[[:space:]]+Cover Letter$'
      awk '/Dear Hiring Manager/{greeting=1} /InsertTextHere/ && greeting{body=1} END{exit !body}' "$pdf.txt"
      ;;
  esac
  pdfinfo -url "$pdf" | grep -F 'mailto:candidate@example.com'
done
) 2>&1 | tee "$out/run.log"
```

## Drive

Read `skill://verify-application-pdfs/features/README.md`. Launch drives the mapped paths in one batch. Check each result separately.

## Evidence

Require exit zero and both document titles and the email link in each PDF. Keep `run.log` and the feature outputs in the printed directory. A missing result blocks that feature.

## Cleanup

Keep the PDFs and extracted text. The compiler writes its auxiliary files beside the PDFs. Confirm `test -s "$out/run.log"` afterwards.

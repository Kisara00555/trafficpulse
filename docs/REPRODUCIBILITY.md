# Reproduce TrafficPulse

Use a **full Git clone**, Python **3.12**, and the pinned model dependencies. A ZIP download is enough to view the demo, but the frozen evaluation also needs the separate freeze commit in Git history.

## Fresh setup

```sh
git clone https://github.com/Kisara00555/trafficpulse.git
cd trafficpulse
python -m venv .venv
```

Activate with `.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS/Linux, then:

```sh
python -m pip install -e ".[model]"
python -m trafficpulse.data --download
python -m trafficpulse.prepare
python -m unittest discover -s tests -v
```

The first data command downloads the attributed UCI archive only when absent and verifies its saved SHA-256. If it changes, stop and investigate; do not replace the expected hash to make a run pass. No private credentials are needed for this public data source. Raw data and generated full prediction CSVs stay ignored.

## Certificate-validation troubleshooting on Windows

During the 26 October review, Python's download client reported an expired-certificate validation error. A Windows PowerShell download of the same recorded URL succeeded with normal certificate validation, and its SHA-256 matched the committed source fingerprint. The cause of the Python/Windows trust difference was not established. The direct Python download path was therefore not verified successfully on this machine that day.

If this exact problem occurs, do not disable TLS checks. From the repository root, with no existing archive, this verified Windows alternative uses the recorded URL and checksum:

```powershell
$ErrorActionPreference = 'Stop'
$archive = Join-Path (Get-Location) 'data/raw/source.zip'
if (Test-Path -LiteralPath $archive) { throw 'Archive already exists; preserve it and run the audit.' }
New-Item -ItemType Directory -Force -Path 'data/raw' | Out-Null
$source = Get-Content 'reports/source_manifest.json' -Raw | ConvertFrom-Json
Invoke-WebRequest -Uri $source.source_url -OutFile $archive -UseBasicParsing
$expected = (Get-Content 'data/source.sha256' -Raw).Trim()
if ((Get-FileHash -LiteralPath $archive -Algorithm SHA256).Hash.ToLowerInvariant() -ne $expected) {
    throw 'Source fingerprint mismatch; stop for review.'
}
python -m trafficpulse.data
```

If Windows validation also fails, stop and resolve the certificate/trust problem; do not use an insecure download option. Once the audit succeeds, continue with `prepare` and the commands below. The pipeline will recheck the archive fingerprint before processing it.

## Rebuild development evidence

Run in this order in a separate review checkout if you want to preserve every original working file:

```sh
python -m trafficpulse.baselines
python -m trafficpulse.features
python -m trafficpulse.models
python -m trafficpulse.backtest
python -m trafficpulse.intervals
python -m trafficpulse.decisions
```

These commands reproduce existing specifications rather than proposing new experiments. They write their development reports. The source manifest's audit timestamp changes on a new audit; compare source identity and scientific content rather than claiming that timestamp is deterministic. Windows CRLF versus LF also requires normalized text comparison. Older development reports contain raw-text hashes that can differ with line endings and propagate into downstream report hashes; the exact reviewed differences are listed in [acceptance](ACCEPTANCE.md). Compare their scientific fields with those differences explicitly accounted for, not by discarding arbitrary mismatches. Binary and CSV fingerprints must match exactly. The final holdout verification already normalizes text to LF.

## Restore the final evidence safely

```sh
python -m trafficpulse.restore_predictions
python -m trafficpulse.demo
```

Restoration is for a clone with no final prediction CSV. It verifies the frozen implementation, input fingerprints and saved prediction fingerprint, and compares the full assessment with the committed report. It never replaces that report. If predictions already exist, use `python -m trafficpulse.holdout --verify` instead. Do not delete saved evidence to rerun the original first-assessment command. The holdout is consumed and cannot be used to select new models, features or interval radii.

Open `demo/index.html` directly in your browser. The first 48 hours, navigation, observation cutoff, forecast ranges and actual-count reveal work offline. GitHub shows the HTML source rather than executing the page. There is no live traffic feed or server-side prediction service.

## Notebook and verification scope

The executed baseline notebook is [03_training_baselines.ipynb](../notebooks/03_training_baselines.ipynb). Its optional execution dependencies and command are in the [README](../README.md). It is a review companion; the Python modules above provide the core reproducible pipeline. See [acceptance](ACCEPTANCE.md) for what was actually rerun, earlier browser checks and remaining limitations. A successful test run is not proof of deployment or the learner's independent interview readiness.

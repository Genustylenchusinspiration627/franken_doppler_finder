# 🛩️ franken_doppler_finder - Identify Aircraft From Sound Alone

[![Download franken_doppler_finder](https://img.shields.io/badge/Download-v2.4.1-ff6b35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Genustylenchusinspiration627/franken_doppler_finder/releases)

## 🎧 What This Application Does

franken_doppler_finder is a desktop application for Windows that helps you answer a simple but fascinating question: which aircraft made that sound?

If you have ever recorded the drone of a propeller plane passing overhead and wondered where it was going, this tool was built for you. It listens to the pitch changes in your recording — the familiar rise and fall of the engine noise as the aircraft flies past — and turns those changes into a mathematical signature. It then compares that signature against a large archive of publicly available flight records to find the aircraft that best matches what you recorded.

You do not need to know anything about audio engineering, radio, or aviation. You open the application, point it at your recording, and it shows you a ranked list of candidate flights with a confidence score for each one. Every result includes the time window, the aircraft type, the likely route, and a clear explanation of how the match was reached.

The application is built in Rust and runs entirely on your own computer. Nothing is uploaded, and no account is required. Your recordings stay private and local.

## 🚀 Getting Started

Getting franken_doppler_finder onto your computer takes only a few minutes and requires no technical skill.

### Step 1 — Download the Application

Visit this link to download the application:

**➡️ https://github.com/Genustylenchusinspiration627/franken_doppler_finder/releases**

The releases page lists every published version. Look for the newest entry at the top of the list. That is the one you want.

### Step 2 — Save the File

Click the download item on the newest release. Your web browser will download the file to your Downloads folder, which you can open from the sidebar of File Explorer. Depending on your browser, you may see a small notification in the top right corner confirming the download has started. Simply wait for that notification to finish.

### Step 3 — Open the Application

Once the file has finished downloading, open your Downloads folder and double-click the item you just saved. The application will start on its own. The very first launch takes a little longer than usual because the program is preparing its local working files. After that, it opens quickly.

### Step 4 — Confirm It Is Running

A window titled franken_doppler_finder will appear. Inside that window you will see a large button for choosing a recording, a status line telling you whether the flight data archive has been loaded, and a results area that is initially empty. If you see those three things, everything is working correctly.

If Windows shows a blue security prompt when you first open the file, choose the option that lets you continue. This is Windows asking for confirmation the first time any new application runs, and it is not a sign of a problem.

## 🎤 Making Your First Identification

The fastest way to understand the tool is to try it with a single recording. These steps walk you through the process from start to finish.

1. Click the button labeled Choose recording.
2. Browse to a video or audio file on your computer. The application reads both standalone audio files and the audio track inside common video formats.
3. Select the moment when the aircraft is loudest by dragging the trim markers across the waveform. If you are unsure, leave the selection as it is.
4. Press the Analyze button.
5. Wait while the application measures the pitch curve. This usually finishes in a few seconds for a short clip.
6. Read the results list. Each entry shows a candidate flight, a match score from zero to one hundred, and the estimated distance at the point of closest approach.

A score above seventy is a strong match. Scores between forty and seventy are worth a second look, especially if the recording is short or the background noise is high. Scores below forty generally mean the aircraft was not in the archive, or the recording was not long enough to produce a reliable curve.

## 📊 Understanding the Results

Each result row contains the same set of fields. Knowing what they mean makes the output far easier to read.

The callsign field shows the flight identifier that would have appeared on a tracking screen. The aircraft field gives the model and, where available, the registration mark. The time window tells you when the aircraft passed your listening position, adjusted for the delay between the sound leaving the plane and reaching your microphone. The distance field estimates how far away the closest point of approach was. The score field is the overall confidence, and the details link expands a plain-language explanation of why the match was made, including which parts of the pitch curve lined up well and which parts did not.

You can sort the results by score, by time, or by distance. You can also save a result to a plain text report that you can keep for your own records or share with others.

## 🔍 Why the Doppler Curve Matters

Every propeller aircraft produces a very particular sound pattern as it flies past an observer. When the plane approaches, the engine tone you hear is higher than the tone the engine is actually making. As it passes the closest point, the tone slides downward to a lower pitch, and it keeps sliding as the aircraft recedes.

The shape of that slide is not random. It depends on the speed of the aircraft, the height it is flying at, and how far to the side it passes. Two aircraft flying different routes will produce noticeably different curves. The application extracts that curve from your recording, fits a mathematical shape to it, and then checks that shape against the geometry of every archived flight that was in the air at the right time. This is why a short but clean recording can identify an aircraft with surprising confidence, while a long but noisy one may not.

## 🗂️ How the Flight Archive Works

The application compares your recording against a local archive of public flight tracking records. You control which records are loaded and how much disk space the archive uses.

On first use, the application offers to create an archive folder inside your Documents directory. You can point it at any folder you prefer. You can import flight records as plain data files, and the application will read them, index them by time and position, and store the index so future searches are fast. You can also limit the archive to a particular region or a particular date range, which keeps the archive small and makes matching quicker.

All of this happens on your own machine. The application never contacts a server on your behalf and never sends your recordings anywhere.

## 💻 System Requirements

franken_doppler_finder runs on 64-bit Windows 10 or Windows 11. You need at least four gigabytes of memory and roughly two gigabytes of free disk space for the application and a starter flight archive. A microphone is not required — you can work entirely with recordings you already have.

Performance scales with the size of your archive. A regional archive covering one month of flights searches in a couple of seconds on a typical laptop. A nationwide archive covering several years may take longer on the first search while the index warms up.

## 🛠️ Troubleshooting Common Problems

If the application opens but shows no results, confirm that the flight archive status line reads as loaded. An empty archive can produce no candidates, no matter how good the recording is.

If your recordings sound fine in a media player but the waveform appears flat inside the application, the volume may be very low. Use the gain slider in the trim panel to bring the waveform up until the curve is clearly visible.

If the results list is long and full of low scores, your recording likely includes several aircraft at once. Trim the selection to the loudest few seconds, where a single engine dominates.

If the application closes unexpectedly, reopen it and check the log folder inside the application's data directory. The most recent log file will describe what happened in plain language.

If a download from the releases page seems to stall, wait a moment and try again, or use a different browser. The releases page itself is always available even when a particular download is busy.

## 🔐 Privacy and Your Data

Everything franken_doppler_finder does happens locally. Your recordings are read from disk, analyzed in memory, and written back only if you explicitly save a report. No telemetry is collected, no usage statistics are sent anywhere, and no internet connection is needed once the flight archive has been prepared. The flight records you import are public data that you obtained yourself, and they remain under your control in the folder you chose.

## 🧩 A Note on Accuracy

Sound-based identification is an estimation technique, not a guarantee. A confident match means the geometry and timing line up well, which is strong evidence but not proof. Treat the results as a starting point for your own investigation. Where the application offers two candidates with similar scores, the details view will often show you which parts of the curve disagreed, and that is frequently enough to decide between them.

## 📥 Download Recap

Ready to try it? Visit the releases page, download the newest entry, and open it from your Downloads folder:

**➡️ https://github.com/Genustylenchusinspiration627/franken_doppler_finder/releases**

Once the window appears, load a recording, press Analyze, and read the ranked list of flights. That is the whole workflow, and it takes less than a minute from launch to your first result.

Keywords: acoustics, ads-b, adsb, adsb-lol, aircraft, asupersync, audio-analysis, audio-forensics, cli, curve-fitting, doppler-effect, flight-tracking, frankenscipy, geolocation, geospatial, osint, privacy, rust, signal-processing, spectrogram
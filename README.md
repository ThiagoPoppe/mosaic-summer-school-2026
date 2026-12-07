# MOSAIC Summer School 2026

[![Static Badge](https://img.shields.io/badge/-Drive_%F0%9F%97%82%EF%B8%8F_(Slides_%26_Solutions)-lightgreen)](https://drive.google.com/drive/folders/13xkAP2VurHfASkSFFoUICsV5gsQ2QuEv?usp=sharing)
 [![Static Badge](https://img.shields.io/badge/GTZAN%20Dataset%20%F0%9F%92%BE-lightblue)](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification) [![Static Badge](https://img.shields.io/badge/Implementation%20Notebook%20%F0%9F%93%93-lightgray)](audio_fingerprinting.ipynb) 
 [![Static Badge](https://img.shields.io/badge/Interactive%20Sandbox%20%F0%9F%93%93-lightgray)](fingerprinting_sandbox.ipynb)

## Breaking Shazam: An Introduction to Audio Fingerprinting

An interactive introduction to **Music Information Retrieval (MIR)** through audio fingerprinting. Inspired by the original Shazam algorithm proposed by [Wang (2003)](https://www.ee.columbia.edu/~dpwe/papers/Wang03-shazam.pdf), this Summer School explores how computers identify music recordings from short audio excerpts, how audio fingerprints are constructed, and under which real-world conditions the algorithm starts to fail.

The activities combine theoretical presentations, guided implementations, and an open experimental sandbox, allowing participants to understand, reproduce, and stress-test a classic music identification system.

<!-- ---

## 📚 Materials

| Resource | Description |
|:---|:---|
| 📁 [Presentation Slides](SLIDES_LINK) | Theoretical presentations covering MIR and Audio Fingerprinting. |
| 📓 [Interactive Notebook](notebooks/interactive.ipynb) | Explore audio fingerprinting through interactive experiments and challenge the algorithm with different audio transformations. |
| 📓 [Audio Fingerprinting Notebook](notebooks/audio_fingerprinting.ipynb) | A guided implementation and breakdown of the original Shazam algorithm. |

> **Note:** Presentation slides will be hosted externally (Google Drive). Notebook links will be updated as the materials become available.

--- -->

## 🛠️ Environment Setup

You can run the notebooks either in the cloud via **Google Colab** or locally on your machine.

### Option 1: Google Colab (Recommended for quick start)
No local installation is required. To run any notebook in the cloud:

1. Download the `.ipynb` file you want to run from this repository (or go to [Google Colab](https://colab.research.google.com/), select **File → Open notebook → GitHub**, and search for `ThiagoPoppe/mosaic-summer-school-2026`).
2. If you downloaded the file locally, upload it via **File → Upload notebook**.
3. Uncomment and run the setup cell at the beginning of the notebook.

### Option 2: Local Installation
If you prefer running the material locally, we recommend creating an isolated Python virtual environment (`.venv`) and installing **JupyterLab** for the best experience with interactive audio players and widgets:

1. **Clone the repository:**
    ```bash
    git clone https://github.com/ThiagoPoppe/mosaic-summer-school-2026.git
    cd mosaic-summer-school-2026
    ```

2. **Create and activate a virtual environment:**
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

3. **Install FFmpeg (Required for audio processing):**
    ```bash
    # On Ubuntu / Debian:
    sudo apt update && sudo apt install ffmpeg

    # On Fedora:
    sudo dnf install ffmpeg

    # On Arch Linux:
    sudo pacman -S ffmpeg
    ```

4. **Install dependencies and JupyterLab:**
    ```bash
    pip install --upgrade pip
    pip install -r requirements.txt
    pip install jupyterlab
    ```

5. **Launch JupyterLab:**
    ```bash
    jupyter lab
    ```
    
## 🗓️ Schedule

### Morning – Theory

| Time | Activity |
|:---|:---|
| 09:00 – 10:30 | **Introduction to Music Information Retrieval (MIR)** – Overview of the field, its applications, and classical MIR tasks. |
| 10:30 – 12:00 | **Audio Fingerprinting and Shazam** – Introduction to music identification and the original Shazam algorithm (Wang, 2003). |

### Afternoon – Hands-on

| Time | Activity |
|:---|:---|
| 14:00 – 15:30 | **Understanding Shazam** – A guided implementation of the audio fingerprinting pipeline (STFT, constellation maps, combinatorial hashing, and database matching) in Python. |
| 15:30 – 15:45 | **Coffee Break** |
| 15:45 – 17:15 | **Stress-Testing Shazam (Audio Degradation Sandbox)** – An open experimental session using the GTZAN dataset and audiomentations to evaluate fingerprint survival and retrieval accuracy against real-world distortions (noise, 2G compression, pitch shifts, and time stretching). |

*Schedule is tentative and subject to change.*

---

## 🎯 Learning Objectives

By the end of this Summer School, participants should be able to:

- Understand the fundamentals of Music Information Retrieval and audio-based music identification.
- Explain the main concepts behind audio fingerprinting.
- Understand how Shazam constructs and matches audio fingerprints.
- Implement a simplified audio fingerprinting system using Python.
- Investigate the robustness and limitations of audio fingerprinting under different audio transformations.

---

## 🔬 Topics Covered

- Music Information Retrieval (MIR)
- Audio representations and spectrograms
- Spectral peak detection
- Constellation maps
- Audio fingerprint construction
- Hash-based music identification
- Audio matching and temporal alignment
- Audio data augmentation (audiomentations), noise, pitch shifting, and time stretching

---

## 📖 References

Wang, A. (2003). *An Industrial-Strength Audio Search Algorithm*. Proceedings of the 4th International Conference on Music Information Retrieval (ISMIR), 2003.

---

**Shazam is a registered trademark of Apple Inc. This is an independent educational summer school.**

**Organized by the MOSAIC Research Group (UFMG) alongside LAMIR 2026.**

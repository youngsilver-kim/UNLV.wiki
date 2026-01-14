# Fourier transform

how the frequence is changing?
reading and understanding spectogram is important information to recognize which world people is saying.
so u every vocal data have label

---

# Nyquist-Shannon sampling theorem

sometimes high frequency component is cutted off
so take windows and during preprocessing, detect spectograms and change into amplitude.

---

# WHAT IS AMPLITUDE?

![Image](https://images.squarespace-cdn.com/content/v1/60808497d3ad1e29c346fe97/d751cdd3-7652-4ab8-b0d4-d48e33643cf6/Huards_EN.jpg)

![Image](https://upload.wikimedia.org/wikipedia/commons/c/c5/Spectrogram-19thC.png)

![Image](https://soundcmd.com/wp-content/app-m2v/images/pattern-3.webp)

## Amplitude (in Green–Yellow Audio Visualizations)

In green–yellow audio images (commonly used in audio visualizers or spectrogram-like displays), **amplitude is represented by color intensity, not by a line graph**.

---

### What Amplitude Means

**Amplitude** refers to the **strength or magnitude of a signal**.
In audio, it corresponds to **loudness (volume)** or **energy**.

---

### How to Read the Colors

In these color-based visualizations:

* **Yellow / bright colors** → **High amplitude** (strong signal, loud sound)
* **Green / darker colors** → **Low amplitude** (weak signal, quiet sound)

The color scale replaces the vertical height used in traditional graphs.

---

### Important Distinction

* **Color (green → yellow):** Amplitude (signal strength)
* **Position (horizontal or vertical):** Often represents **time** or **frequency**, depending on the visualization

> The color itself does **not** represent frequency.
> It represents how strong the signal is at that time or frequency.

---

### Practical Interpretation

* More yellow areas → louder or more energetic sound
* Mostly green areas → quieter or less energetic sound
* Rapid color changes → high dynamic range

---

### One-Line Summary

**In green–yellow audio images, amplitude is encoded as color brightness:
yellow means stronger, green means weaker.**

This interpretation is standard in audio analysis, spectrograms, and machine-learning audio features!

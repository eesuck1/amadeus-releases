<p align="center">
  <img src="images/amadeus.svg" width="512" height="512" alt="Amadeus logo">
</p>

<h1 align="center">Amadeus</h1>

<p align="center">
  <a href="https://github.com/eesuck1/amadeus-releases/releases/latest/download/Amadeus.exe"><b>Download for Windows</b></a>
</p>

Fast editor for Lean 4 and Mathlib. Written in C, one 5 MB exe, no installation. _Application still in beta, so there can be bugs, also we have not created a certificate yet so Windows Smart Screen will show up: More info, Run anyway_.

![Amadeus in use](images/amadeus.gif)

|||
|------------|-----------------------------------------------------------------------------------|
| Goals      | drawn as formulas, what the last step changed is marked                           |
| Tactics    | tried in a field beside the proof, the code changes only on Enter                 |
| Search     | all of Mathlib by name or by formula: `a * b = b * a` finds `mul_comm`            |
| Checking   | while you type, theorems get a mark when they are proved                          |
| Errors     | the common ones explained in plain words                                          |
| Symbols    | `\N`, `\sum`, `\in` turn into ℕ, ∑, ∈                                             |
| Editor     | completion, several carets, split view, find and replace, soft wrap               |
| Saving     | automatic, text that could not be written is brought back at the next start       |
| Themes     | light, dark                                                                       |
| Languages  | English, Ukrainian                                                                |
| Updates    | signed, installed in one click                                                    |

## Speed

Measured with the whole of Mathlib on a Ryzen 5 3600 and RTX 4060.

|||
|------------------------------------|----------------------------------|
| Start                              | 0.3 s                            |
| File with `import Mathlib` checked | 0.2 s after the start            |
| Search by formula                  | 5 ms                             |
| One frame                          | 1.1 ms                           |
| RAM                                | 220 MB, 190 MB more for Lean     |
| CPU when idle                      | 0%                               |

The first start is slower: Amadeus prepares Mathlib once, 5 to 8 minutes on this computer. You can write meanwhile.

## Requirements

64-bit Windows 10 or newer, any x64 processor, a video card with OpenGL 3.3, 1 GB of disk space for the prepared Mathlib.

Lean v4.37.0 and a built Mathlib for it. Amadeus looks for them on the computer by itself, but does not download them yet.

Only builds are here, the source is private.

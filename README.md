# MODO

**A music workstation for turning a performance into an editable arrangement.**

A pianist plays a short phrase, holds a note a little longer and comes in just behind the beat. How much of that feel survives when the phrase becomes a full arrangement? That question guides MODO, an independent project by Tuan Vu Minh.

## The musician’s workflow

| Stage | What the musician controls |
| --- | --- |
| Play | Start with a keyboard part, chord pads or a drum pattern. |
| Arrange | Work with individual MIDI notes, instrument parts and sections of the song. |
| Refine | Adjust timing, note length, dynamics and sound before export. |

## MODO Core

Core is an experimental 181-million-parameter model for piano, solo instruments and multi-instrument arrangements. The goal is to suggest parts that musicians can edit note by note and eventually run on their own hardware.

A first research question is how well a compact model can follow the beat while retaining expressive timing. The evaluation plan combines timing, duration and velocity measurements with blind listening comparisons.

## Early engineering results

Short training-loop checks on **synthetic inputs** measured throughput on one GPU at a time. Each run completed eight optimizer updates.

| GPU | Input tokens per second |
| --- | ---: |
| NVIDIA A100 40 GB | 29,957 |
| NVIDIA H100 80 GB | 57,290 |

These checks establish that the training loop runs. Full training and listening tests are still ahead.

### Compiler pilot

Two independent A100 trials compared CloudRift’s Emmy 0.3.27 with eager PyTorch on isolated operations using random inputs. In BF16, SiLU gating took 82–88 microseconds with Emmy and about 95 with PyTorch. RMS normalization took 83–92 microseconds with Emmy and 15–16 with PyTorch. These forward-pass results show why each operation needs testing before estimating any effect on a full training run.

---

This repository is a project overview. The implementation, model weights and music collection remain private.

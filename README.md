<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Tkinter Digital Clock — Python Real-Time HH:MM:SS Desktop Clock." width="100%">
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-Tkinter-007BA7?style=flat-square&labelColor=050505&logo=python&logoColor=F8FAFC">
  <img alt="Refresh" src="https://img.shields.io/badge/Timer-after(1000ms)-00A6D6?style=flat-square&labelColor=050505">
  <img alt="Branch" src="https://img.shields.io/badge/Source-pythoncode%20branch-8B5CF6?style=flat-square&labelColor=050505">
</p>

<h3 align="center">A lightweight Python Tkinter digital clock displaying real-time `HH:MM:SS` updates every second in a high-contrast cyan-on-black interface.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-non-blocking-timer-loop">Non-Blocking Timer Loop</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Using blocking `time.sleep(1)` loops inside a GUI freezes the window and prevents responsive repainting or clean closing.

Desktop timers must schedule periodic updates through the GUI toolkit's own event queue:

**How does `clock_label.after(1000, update_time)` keep a Python Tkinter clock responsive in under 20 lines?**

---

## ◆ The solution

Tkinter Digital Clock (`digitalclock.py`) leverages Tkinter's non-blocking `.after()` scheduler and Python's standard `time` module:

- Real-time `HH:MM:SS` formatting via `time.strftime("%H:%M:%S")`
- Non-blocking 1-second refresh loop using `clock_label.after(1000, update_time)`
- High-contrast `cyan` on `black` styling with `40pt` Helvetica display inside a fixed `300x100` window
- Zero external pip packages—built exclusively with Python's standard library

```text
Initialize Tk Window (300x100, black)
       ↓
Format System Time (%H:%M:%S)
       ↓
Update clock_label Text
       ↓
Schedule after(1000, update_time)
       ↓
Run Tkinter mainloop()
       ↺
```

Implemented in `digitalclock.py` on the `pythoncode` branch.

---

## ◆ How it works

<p align="center">
  <b>Create Tk → Read System Time → Update Label → Wait 1000ms → Repeat</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Standard Library Only**

Requires only built-in `tkinter` and `time` modules.

</td>
<td width="33%" valign="top">

**Non-Blocking Tick**

Schedules each tick via `.after(1000, update_time)` without freezing the UI thread.

</td>
<td width="33%" valign="top">

**High-Contrast Readout**

Uses `#000000` background with `cyan` `40pt` typography for instant legibility.

</td>
</tr>
<tr>
<td valign="top">

**Fixed Compact Frame**

Locks geometry at `300x100` (`resizable(False, False)`) as a clean desktop widget.

</td>
</tr>
</table>

---

## ◆ Non-Blocking Timer Loop

`digitalclock.py` demonstrates clean event-loop scheduling in minimal Python:

- `time.strftime("%H:%M:%S")` reads local 24-hour clock time.
- `app.mainloop()` processes window events and timer callbacks smoothly.

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/tkinter-timer.svg" alt="Non-Blocking .after() Tick" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/clock-theme.svg" alt="Cyan-on-Black Widget" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Tkinter Digital Clock Workflow" width="100%">
</p>

A self-rescheduling `.after(1000)` callback keeps the display accurate without spinning threads or blocking `mainloop()`.

---

## ◆ Why Tkinter Digital Clock

Learning event-driven timer callbacks early prevents one of the most common GUI mistakes: freezing windows with `sleep()`.

**Under 25 lines. Zero dependencies. Always on time.**

---

## ◆ Product

### Tkinter Window (`app`)

Fixed `300x100` dark window holding the centered `clock_label`.

### Timer Loop (`update_time`)

Updates `HH:MM:SS` every `1000ms` using `.after()`.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Language | Python 3 |
| GUI Toolkit | Tkinter (`tkinter.Label`, `tkinter.Tk`) |
| Time Formatting | Python Standard Library `time` |
| Source Branch | `pythoncode` (`digitalclock.py`) |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Tkinter Digital Clock System Architecture" width="100%">
</p>

- Source code (`digitalclock.py`) resides on the `pythoncode` branch.

---

## ◆ Local Setup & Usage

Checkout the `pythoncode` branch where `digitalclock.py` resides:

```bash
git clone https://github.com/pothireddybhavyasri/digital_clock.git
cd digital_clock
git checkout pythoncode
python digitalclock.py
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/digital_clock**](https://github.com/pothireddybhavyasri/digital_clock)

---

## ◆ Built with purpose

> **Clean desktop utilities do not need complexity—just non-blocking scheduling and crisp legibility.**

**Pure Python. Non-blocking ticks. Cyan-on-black clarity.**

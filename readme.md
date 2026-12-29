# verticalchronology v2.3

Vertical timelines with TikZ, events, recurring events, parallel period bands,
an optional secondary calendar, and either a time-proportional or ordered layout.

## Installation

Put `verticalchronology.sty` beside your LaTeX document and load
`\usepackage{verticalchronology}`. Requires current LaTeX and TikZ/PGF.

## Quick example

All dated commands go **inside** the environment. The earliest year is at the
bottom; the latest is at the top. Years can be negative, zero or positive.

```latex
\documentclass{article}
\usepackage[paperwidth=25cm,paperheight=25cm,margin=1.5cm]{geometry}
\usepackage{verticalchronology}
\begin{document}

\pgfmathsetseed{42} % Optional: repeatable random period colours
\begin{verticalchronology}[
  height=15cm,
  event width=5cm,
  ordered=true,
  reference year=622,
  date format=\ChronoHistoricalYear,
  left calendar,
  calendar distance=4cm,
  calendar label={Hijri},
  calendar event markers,
  calendar event label=\ChronoHijriYear,
  period columns=2,
  period lines
]{\ChronoBCE{1000}}{2025}
  \ChronoPeriodHeading{1}{Period A}
  \ChronoPeriodHeading{2}{Period B}
  \ChronoPeriod{\ChronoBCE{1000}}{622}{Automatic colour}
  \ChronoPeriod{622}{2025}[teal]{Explicit colour}
  \ChronoPeriodIn{2}{0}{1500}{Another random colour}
  \ChronoPeriodIn[rotate=-90]{2}{1500}{2025}[violet]{Later}

  \ChronoEvent{1455}{Gutenberg Bible printed}
  \ChronoEvent{622}{Hijra}
  \ChronoEvent{622}{Start of the Hijri era}
  \ChronoEvent[0.15cm]{30}{Early Christianity}
  \ChronoPeriodicEvent[1986]{1758}{76}{Approximate comet cycle}
  \ChronoTick{1000}
  \ChronoLeft{500}{Left annotation}
  \ChronoCalendarTick{1200}
  \ChronoCalendarDate{1500}{Calendar label}
  \ChronoPeriodLine{622}
  \ChronoPeriodLineMC{2}{1500}
\end{verticalchronology}

\end{document}
```

The example is intentionally declared out of chronological order. Dated
items still appear in chronological order.

## Commands

| Command | Example / purpose |
| --- | --- |
| `\begin{verticalchronology}[options]{first}{last}` | `\begin{verticalchronology}[height=20cm]{-1600}{750}` — starts a timeline. End with `\end{verticalchronology}`. |
| `\ChronoEvent[offset]{year}{text}` | `\ChronoEvent{622}{Hijra}` or `\ChronoEvent[0.25cm]{622}{Hijra}` — label offset as a TeX dimension (default `0pt`); same-date events share a tick and centered brace. The first offset applies to the whole group. |
| `\ChronoPeriodicEvent[end]{start}{period}{text}` | `\ChronoPeriodicEvent[1986]{1758}{76}{Comet}`; omit `[end]` to repeat up to the timeline's latest year. The interval must be positive. |
| `\ChronoTick{year}` | `\ChronoTick{1000}` — unlabeled main-axis tick. |
| `\ChronoLeft[offset]{year}{text}` | `\ChronoLeft[0.2cm]{500}{Annotation}` — label on the left of the main axis. |
| `\ChronoCalendarTick{year}` | `\ChronoCalendarTick{1000}` — explicit tick on the alternate axis. |
| `\ChronoCalendarDate[offset]{main year}{label}` | `\ChronoCalendarDate[-2mm]{622}{1 AH}` — alternate-calendar label at the corresponding main-axis year. |
| `\ChronoPeriod[style]{start}{end}[colour]{text}` | `\ChronoPeriod{-400}{0}{Random}` or `\ChronoPeriod{-400}{0}[blue]{Explicit}` — period in column 1. |
| `\ChronoPeriodIn[style]{column}{start}{end}[colour]{text}` | `\ChronoPeriodIn[rotate=-90]{2}{0}{622}[orange!70!red]{Era}` — period in a selected column. |
| `\ChronoPeriodHeading[style]{column}{text}` | `\ChronoPeriodHeading{2}{Dynasty}` — column heading; column numbers start at 1. |
| `\ChronoPeriodLine{year}` | `\ChronoPeriodLine{622}` — horizontal boundary from the main axis to column 1. |
| `\ChronoPeriodLineMC{column}{year}` | `\ChronoPeriodLineMC{2}{622}` — horizontal boundary to the specified column. |
| `\newscale{start}{end}{factor}` | `\newscale{-405}{-350}{10}` — zoom part of a scaled timeline. Declare inside the environment before dated commands. |
| `\ChronoBCE{year}` | `\ChronoBCE{3300}` — converts 3300 BCE to astronomical year −3299 (1 BCE is year 0). |
| `\ChronoHistoricalYear{year}` | `\ChronoHistoricalYear{-3299}` — displays 3300 BCE; use as `date format=\ChronoHistoricalYear`. |
| `\ChronoHijriYear{year}` | `\ChronoHijriYear{622}` — arithmetic Hijri year at 31 December of the input Gregorian year; supports negative years, no year zero. |

Optional square brackets may be omitted. For the period commands, the first
optional argument is the existing TikZ node style, and the second (after the
dates) is the colour. This **replaces** the old mandatory colour argument:
change `\ChronoPeriod{0}{622}{blue}{Era}` to
`\ChronoPeriod{0}{622}[blue]{Era}`. Omit the colour or use `[]` for a random
choice from a palette. Explicit colours accept ordinary xcolor expressions.
An empty period label `{}` draws only the band.

## Layout modes

- **Scaled (default)**: `ordered=false`. The unscaled axis has the specified `height`.
  Local scale intervals adjust its physical length; each actual change is
  marked with // on both visible axes. Intervals must not overlap. For example:

  ```latex
  \begin{verticalchronology}[height=20cm,event width=10cm]{-1600}{750}
    \newscale{-405}{-350}{10}
    \ChronoEvent{-1500}{Earlier event}
    \ChronoEvent{-400}{Zoomed-in event}
  \end{verticalchronology}
  ```

- **Ordered**: `ordered=true` (or simply `ordered`). The axis is exactly
  the specified `height`. Distinct dates — including the two endpoints, period endpoints,
  explicit ticks, annotations, and alternate-calendar markers — are evenly
  spaced, independently of the elapsed time between them. Dates outside the
  configured range are best avoided. All commands are collected and sorted
  automatically in the same compilation, with no auxiliary-file pass.
  `\newscale` is ignored with a warning in this mode. Increase the height if
  long or grouped labels overlap. Use robust LaTeX commands (or `\protect`
  fragile commands) in deferred annotations, calendar labels and period labels.

## Environment options

All explicit dimensions and label offsets **require a unit**, such as `20cm`,
`5mm`, `12pt`, or a LaTeX length expression such as `0.5\linewidth`.
Positive offsets move labels up; negative offsets move them down. Relative
font units (`em`, `ex`) in an offset are evaluated in the label font.
Use `0pt` for zero lengths. Dates, column numbers, recurrence intervals and
scale factors remain unitless. The old bare-number lengths are no longer accepted.

| Options | Default / purpose |
| --- | --- |
| `height`, `event width` | `22cm`, `10cm` |
| `ordered` | `false`; equal spacing when true |
| `period columns`, `period width`, `period gap` | `1`, `1.6cm`, `1.5mm` |
| `date format` | Numeric labels; e.g. `date format=\ChronoHistoricalYear` |
| `reference year` | Empty; e.g. `reference year=686` adds (−100), (0), (+100) at dates 586, 686, 786 |
| `axis color`, `event color` | `black!45`, `blue!45!black` |
| `left calendar`, `calendar distance`, `calendar color` | `false`, `2.6cm`, `black!65` |
| `calendar label` | Empty; e.g. `calendar label={Hijri}` |
| `calendar event markers` | `false`; true mirrors main events (including recurrences), with no default ticks |
| `calendar event label` | Empty (tick only); e.g. `calendar event label=\ChronoHijriYear` |
| `period lines` | `false`; true draws internal band boundaries back to the main axis |
| `period line style` | `{black!40,densely dashed,line width=0.45pt}`; standard TikZ drawing options |

Each timeline resets its scale declarations and date registries automatically.

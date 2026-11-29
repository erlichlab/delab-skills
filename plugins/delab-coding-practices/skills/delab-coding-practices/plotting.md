# Plotting: practical ideas

Companion to [`visualisation.md`](visualisation.md) (principle 4 in
[`SKILL.md`](SKILL.md)). That file says *what a figure should say*; this one
collects small, practical *how* ideas for making a panel clean and for
catching common plotting mistakes. The point of the panel still comes first:
state it before you use anything here.

These are **options and examples, not lab rules.** The font size, the
spine style and the stars thresholds below are illustrative; the lab has not
agreed conventions for them. Use them when they help.

## Where the ideas come from

The ideas come from [sciplotlib](https://github.com/Timothysit/sciplotlib) by
Timothy Sit, a Python library of matplotlib helpers for multi-panel
publication figures (style sheets, significance brackets, a collision
checker, a stats report, an interactive layout editor) with an `llms.txt` and
`CLAUDE.md` written to keep LLMs from making common plotting mistakes. It is
one person's "works for me" set-up that grew out of his own papers; treat it
as a source of ideas, not as a standard, and it is **not** a dependency of
anything here. When read (commit `05981f4`) the repository had no `LICENSE`
file, so no code or text was copied: the examples below are written from
scratch to show each idea in the smallest form. Credit and thanks to Tim; if
you want the full-featured version of any idea, go to his library.

The examples share one story: panel **a** shows effect against dose, panel
**b** compares control and drug subjects with a significance bracket. Each
language's blocks are meant to be run in order as one script (with the final
"Putting it together" block last). Python needs `matplotlib`, `numpy` and
`scipy` (`uv run --with matplotlib --with numpy --with scipy python fig.py`),
Julia needs `CairoMakie` and `HypothesisTests`, R needs `ggplot2` and
`patchwork`. Following principle 1, put these in the project's manifest
rather than installing them globally.

## 1. Set the look in one place

A style sheet (or theme) holds fonts, sizes, spines and colours once, so every
panel matches and changing the look is a one-line edit, not a hunt through
plotting calls. Plotting functions then contain only what is specific to that
panel. Keep text editable in PDFs so labels can be touched up in a vector
editor.

Python (a dict here; a `.mplstyle` file loaded with `plt.style.use` is the
same idea and can be shared between projects):

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.collections import PathCollection
from scipy import stats

rng = np.random.default_rng(0)
dose = np.repeat([1.0, 2.0, 4.0, 8.0], 6)
effect = 2.0 * dose + rng.normal(0, 3, dose.size)
control = rng.normal(0, 3, 12)
drug = rng.normal(8, 3, 12)

STYLE = {  # example values, not a lab standard
    "font.family": "sans-serif",
    "font.size": 12,
    "axes.linewidth": 0.8,
    "axes.spines.top": False,
    "axes.spines.right": False,
    "pdf.fonttype": 42,  # keep text as text in the PDF
}
plt.rcParams.update(STYLE)
```

Julia (CairoMakie; `Theme` plays the role of the style sheet):

```julia
using CairoMakie, HypothesisTests, Random, Statistics

rng = MersenneTwister(0)
dose = repeat([1.0, 2.0, 4.0, 8.0], inner = 6)
effect = 2.0 .* dose .+ 3 .* randn(rng, length(dose))
control = 3 .* randn(rng, 12)
drug = 8 .+ 3 .* randn(rng, 12)

const LAB_THEME = Theme(  # example values, not a lab standard
    fontsize = 16,
    Axis = (
        topspinevisible = false, rightspinevisible = false,
        xgridvisible = false, ygridvisible = false,
        spinewidth = 1.5,
    ),
)
set_theme!(LAB_THEME)
```

R (ggplot2; a theme function, applied globally with `theme_set`):

```r
library(ggplot2)
library(patchwork)

set.seed(0)
dose <- rep(c(1, 2, 4, 8), each = 6)
effect <- 2 * dose + rnorm(length(dose), sd = 3)
control <- rnorm(12, 0, 3)
drug <- rnorm(12, 8, 3)

lab_theme <- function() {  # example values, not a lab standard
  theme_classic(base_size = 14) +
    theme(axis.line = element_line(linewidth = 0.5),
          axis.text = element_text(colour = "black"),
          axis.title = element_text(size = 12))
}
theme_set(lab_theme())
```

## 2. End each axis at its first and last tick

An axis line that runs past the last tick suggests data range that is not
there; ending it at the ticks makes the axis say exactly which values were
shown. matplotlib can shorten a spine directly. Call this after limits and
ticks are final, since it reads them.

```python
def end_axes_at_ticks(ax):
    """Shorten the left and bottom spines to span the first to last tick."""
    for spine, axis, (lo, hi) in (
        ("bottom", ax.xaxis, ax.get_xlim()),
        ("left", ax.yaxis, ax.get_ylim()),
    ):
        ticks = [t for t in axis.get_majorticklocs() if lo <= t <= hi]
        ax.spines[spine].set_bounds(min(ticks), max(ticks))
    return ax
```

Makie spines cannot be shortened, so hide them and draw the two lines
yourself (the caller passes the same tick positions it set on the axis):

```julia
function end_axes_at_ticks!(ax, xticks, yticks, limits)
    hidespines!(ax, :l, :b)
    limits!(ax, limits...)
    xlo, ylo = limits[1], limits[3]
    lines!(ax, [first(xticks), last(xticks)], [ylo, ylo]; color = :black, linewidth = 3)
    lines!(ax, [xlo, xlo], [first(yticks), last(yticks)]; color = :black, linewidth = 3)
    return ax
end
```

ggplot2 (3.5.0 or later) has this built in:

```r
end_axes_at_ticks <- function() {
  guides(x = guide_axis(cap = "both"), y = guide_axis(cap = "both"))
}
```

## 3. Small plot helpers: take an axis, draw, return it

A helper that takes an axis (or, in ggplot2, returns a plot object) draws one
thing and can be dropped into any panel of any figure; because it returns the
axis, helpers chain (`end_axes_at_ticks(plot_dose_response(ax, ...))`). This
is principle 8 applied to plotting, shown here with the helper from idea 2.
Pick ticks you can defend: below, one tick per tested dose, so the axis ends
at the lowest and highest dose.

```python
def plot_dose_response(ax, dose, effect):
    """Draw effect against dose into `ax`."""
    ax.scatter(dose, effect, s=40, alpha=0.5, color="black")
    ax.set_xlabel("Dose (mg/kg)")
    ax.set_ylabel("Effect (% change in P(correct))")
    ax.set_xticks(np.unique(dose))  # one tick per tested dose
    ax.yaxis.set_major_locator(plt.MaxNLocator(4))
    return end_axes_at_ticks(ax)
```

```julia
function plot_dose_response!(ax, dose, effect)
    scatter!(ax, dose, effect; markersize = 10, color = (:black, 0.5))
    ax.xlabel = "Dose (mg/kg)"
    ax.ylabel = "Effect (% change in P(correct))"
    xt, yt = [1, 2, 4, 8], 0:6:18
    ax.xticks, ax.yticks = xt, yt
    return end_axes_at_ticks!(ax, xt, yt, (0.4, 8.6, -1.5, 21))
end
```

```r
plot_dose_response <- function(dose, effect) {
  ggplot(data.frame(dose, effect), aes(dose, effect)) +
    geom_point(size = 3, alpha = 0.5) +
    scale_x_continuous(breaks = unique(dose)) +
    scale_y_continuous(breaks = seq(0, 18, 6)) +
    labs(x = "Dose (mg/kg)", y = "Effect (% change in P(correct))") +
    end_axes_at_ticks()
}
```

## 4. Significance brackets

A bracket over the two groups with stars (or an exact p-value) puts the test
result where the eye is, but only if the test is real: draw the bracket from
a p-value you computed, never from a hand-typed label. Give the bracket room
(make sure the axis limit includes it, or it is silently out of view) and
keep the label clear of the line (see idea 5).

```python
def p_to_stars(p):
    for cutoff, stars in ((0.001, "***"), (0.01, "**"), (0.05, "*")):
        if p < cutoff:
            return stars
    return "n.s."


def add_bracket(ax, x1, x2, y, p, height=1.0):
    """Bracket from x1 to x2 at height y, labelled with stars for p."""
    ax.plot([x1, x1, x2, x2], [y, y + height, y + height, y], color="black", lw=0.8)
    ax.annotate(p_to_stars(p), ((x1 + x2) / 2, y + height), xytext=(0, 3),
                textcoords="offset points", ha="center", va="bottom")  # 3 pt clear of the line
    top = ax.get_ylim()[1]
    ax.set_ylim(top=max(top, y + 3 * height))  # a bracket out of view is invisible
    return ax


def plot_group_comparison(ax, control, drug, p):
    """Draw each subject faintly, the group mean bold, and a bracket for p."""
    for x, values in enumerate((control, drug)):
        ax.scatter(np.full(values.size, x) + rng.uniform(-0.1, 0.1, values.size),
                   values, s=40, alpha=0.5, color="black")
        ax.hlines(values.mean(), x - 0.25, x + 0.25, color="black", lw=2)
    ax.set_xticks([0, 1], ["Control", "Drug"])
    ax.set_ylabel("Effect (% change in P(correct))")
    ax.set_xlim(-0.6, 1.6)
    add_bracket(ax, 0, 1, max(control.max(), drug.max()) + 1, p)
    return end_axes_at_ticks(ax)
```

Makie ships `bracket!`:

```julia
function p_to_stars(p)
    p < 0.001 && return "***"
    p < 0.01 && return "**"
    p < 0.05 && return "*"
    return "n.s."
end

"Bracket from x1 to x2 at height y, labelled with stars for p."
function add_bracket!(ax, x1, x2, y, p)
    bracket!(ax, x1, y, x2, y; text = p_to_stars(p), style = :square,
             orientation = :up, linewidth = 1.5, textoffset = 4)
    return ax
end

function plot_group_comparison!(ax, control, drug, p, rng)
    for (x, values) in enumerate((control, drug))
        scatter!(ax, (x - 1) .+ 0.2 .* (rand(rng, length(values)) .- 0.5), values;
                 markersize = 10, color = (:black, 0.5))
        lines!(ax, [x - 1.25, x - 0.75], fill(mean(values), 2); color = :black, linewidth = 4)
    end
    xt, yt = [0, 1], 0:5:15
    ax.xticks, ax.yticks = (xt, ["Control", "Drug"]), yt
    ax.ylabel = "Effect (% change in P(correct))"
    add_bracket!(ax, 0, 1, maximum(vcat(control, drug)) + 2, p)
    return end_axes_at_ticks!(ax, xt, yt, (-0.6, 1.6, -4, 19))
end
```

In ggplot2, `annotate()` layers do the job without another package
(`ggsignif` is a ready-made alternative):

```r
p_to_stars <- function(p) {
  if (p < 0.001) "***" else if (p < 0.01) "**" else if (p < 0.05) "*" else "n.s."
}

add_bracket <- function(x1, x2, y, p, height = 1) {
  list(
    annotate("path", x = c(x1, x1, x2, x2), y = c(y, y + height, y + height, y)),
    annotate("text", x = (x1 + x2) / 2, y = y + height, label = p_to_stars(p),
             vjust = -0.3, size = 5)  # vjust: clear of the line
  )
}

plot_group_comparison <- function(control, drug, p) {
  df <- data.frame(group = rep(c("Control", "Drug"), each = 12), effect = c(control, drug))
  ggplot(df, aes(group, effect)) +
    geom_point(alpha = 0.5, size = 3, position = position_jitter(width = 0.1, height = 0, seed = 1)) +
    stat_summary(fun = mean, geom = "errorbar", aes(ymin = after_stat(y), ymax = after_stat(y)),
                 width = 0.5, linewidth = 1.2) +
    add_bracket(1, 2, max(df$effect) + 1, p) +
    # headroom above the bracket so its stars are not cut off
    scale_y_continuous(breaks = seq(0, 15, 5), expand = expansion(mult = c(0.05, 0.15))) +
    labs(x = NULL, y = "Effect (% change in P(correct))") +
    end_axes_at_ticks()
}
```

## 5. Check that text does not collide with data

Text sitting on a line or dot is the commonest plotting mistake, it is easy
to miss on screen, and it is the kind of thing a code-writing agent produces
and cannot see. Measure it instead: after the layout is final, compare each
text's bounding box with the other texts, the lines and the points, and
**raise** (principle 9) if any overlap. This check caught a real problem while
writing these examples: the first bracket label sat directly on its line.
Then `check_text_collisions` raised, and the 3 pt offset in `add_bracket`
is the fix.

```python
def check_text_collisions(ax, pad_pt=1.0):
    """Raise if any ax.text/annotate box overlaps another text, a line or a point."""
    fig = ax.figure
    fig.canvas.draw()  # a layout that is not final gives wrong boxes
    renderer = fig.canvas.get_renderer()
    pad_px = pad_pt * fig.dpi / 72
    texts = list(ax.texts)
    boxes = [t.get_window_extent(renderer).padded(pad_px) for t in texts]
    found = []
    for i, (text, box) in enumerate(zip(texts, boxes)):
        found += [(text.get_text(), other.get_text())
                  for other, obox in zip(texts[i + 1:], boxes[i + 1:])
                  if box.overlaps(obox)]
        for line in ax.lines:
            path = line.get_path().transformed(line.get_transform())
            if path.intersects_bbox(box, filled=False):
                found.append((text.get_text(), "a line"))
        for coll in (c for c in ax.collections if isinstance(c, PathCollection)):
            radius = 0.5 * np.sqrt(coll.get_sizes().max()) * fig.dpi / 72
            for x, y in ax.transData.transform(coll.get_offsets()):
                if box.padded(radius).contains(x, y):
                    found.append((text.get_text(), "a point"))
                    break
    if found:
        raise ValueError(f"text collides with: {found}")
    return ax
```

**Julia and R: no ported version.** Neither has a short, reliable way to
read back where a label was drawn relative to the data (Makie can give text
bounding boxes, but projecting lines and markers into the same space is more
than a few lines, so it is not worth a half-working copy here). Do the check
by looking at the rendered PNG at the size it will be shown, and in R use
`geom_text(check_overlap = TRUE)` (drops overlapping labels, but only against
other labels) or the `ggrepel` package to keep labels apart. If you need the
full check, run the Python figure through sciplotlib's layout checker or port
the function above.

## 6. Build a figure from separate panels

Each panel is its own helper that draws into an axis it is given; the figure
only arranges them and adds panel letters. Panels can then be developed,
tested and reused one at a time, and one panel can be rerun without redrawing
the rest.

```python
def compose_figure(dose, effect, control, drug, p):
    fig, axes = plt.subplot_mosaic([["a", "b"]], figsize=(8, 3.5), layout="constrained")
    plot_dose_response(axes["a"], dose, effect)
    plot_group_comparison(axes["b"], control, drug, p)
    for label, ax in axes.items():
        ax.text(-0.25, 1.05, label, transform=ax.transAxes, fontsize=16, fontweight="bold")
        check_text_collisions(ax)
    return fig
```

```julia
function compose_figure(dose, effect, control, drug, p, rng)
    fig = Figure(size = (800, 350))
    plot_dose_response!(Axis(fig[1, 1]), dose, effect)
    plot_group_comparison!(Axis(fig[1, 2]), control, drug, p, rng)
    for (label, pos) in zip("ab", (fig[1, 1], fig[1, 2]))
        Label(pos[1, 1, TopLeft()], string(label); font = :bold, fontsize = 24,
              padding = (0, 0, 5, 0))
    end
    return fig
end
```

```r
compose_figure <- function(dose, effect, control, drug, p) {
  plot_dose_response(dose, effect) + plot_group_comparison(control, drug, p) +
    plot_annotation(tag_levels = "a") &
    theme(plot.tag = element_text(face = "bold", size = 20),
          plot.tag.location = "margin", plot.tag.position = "topleft",
          plot.margin = margin(t = 5, r = 5, b = 5, l = 5))
}
```

## 7. Write a stats report next to the figure

A figure legend needs the test, the statistic, the p-value and n for every
panel. Collecting these as the figure is made (not from memory afterwards)
means the legend and the figure cannot drift apart. Make it fail loudly when
a panel has no entry; "no test applies" is an explicit answer (`None`), not a
missing one.

```python
def write_stats_report(path, title, entries, panels):
    """Write a markdown stats report; every panel must be listed (None = no test)."""
    if set(entries) != set(panels):
        raise KeyError(f"panels without a stats entry: {sorted(set(panels) - set(entries))}")
    lines = [f"# {title}", ""]
    for panel in panels:
        lines.append(f"## Panel {panel}")
        if entries[panel] is None:
            lines.append("No statistical test applies.")
        for e in entries[panel] or []:
            lines.append(f"- {e['test']}: {e['what']}, t = {e['statistic']:.2f}, "
                         f"p = {e['p']:.2g}, n = {e['n']}")
        lines.append("")
    with open(path, "w") as f:
        f.write("\n".join(lines))
```

```julia
"Write a markdown stats report; every panel must be listed (nothing = no test)."
function write_stats_report(path, title, entries, panels)
    missing_panels = setdiff(panels, keys(entries))
    isempty(missing_panels) || error("panels without a stats entry: $missing_panels")
    open(path, "w") do io
        println(io, "# ", title, "\n")
        for panel in panels
            println(io, "## Panel ", panel)
            isnothing(entries[panel]) && println(io, "No statistical test applies.")
            for e in something(entries[panel], [])
                println(io, "- $(e.test): $(e.what), t = $(round(e.statistic; digits = 2)), ",
                        "p = $(round(e.p; sigdigits = 2)), n = $(e.n)")
            end
            println(io)
        end
    end
end
```

```r
write_stats_report <- function(path, title, entries, panels) {
  missing_panels <- setdiff(panels, names(entries))
  if (length(missing_panels) > 0) {
    stop("panels without a stats entry: ", paste(missing_panels, collapse = ", "))
  }
  lines <- c(paste("#", title), "")
  for (panel in panels) {
    lines <- c(lines, paste("## Panel", panel))
    if (is.null(entries[[panel]])) lines <- c(lines, "No statistical test applies.")
    for (e in entries[[panel]]) {
      lines <- c(lines, sprintf("- %s: %s, t = %.2f, p = %.2g, n = %d",
                                e$test, e$what, e$statistic, e$p, e$n))
    }
    lines <- c(lines, "")
  }
  writeLines(lines, path)
}
```

## Putting it together

Compute, then draw, then save PNG and PDF (principle 8; the output directory
comes from the command line, not a hard-coded path).

```python
def save_figure(fig, stem):
    for ext in ("png", "pdf"):
        fig.savefig(f"{stem}.{ext}", bbox_inches="tight", dpi=300)


if __name__ == "__main__":
    import sys
    out = sys.argv[1]
    t, p = stats.ttest_ind(control, drug, equal_var=False)
    fig = compose_figure(dose, effect, control, drug, p)
    save_figure(fig, f"{out}/fig_py")
    write_stats_report(f"{out}/fig_py_stats.md", "Figure 1", {
        "a": None,
        "b": [{"test": "Welch t-test", "what": "control vs drug", "statistic": t,
               "p": p, "n": control.size + drug.size}],
    }, panels=["a", "b"])
```

```julia
function save_figure(fig, stem)
    for ext in ("png", "pdf")
        save("$stem.$ext", fig; px_per_unit = 3)
    end
end

out = ARGS[1]
test = UnequalVarianceTTest(control, drug)
fig = compose_figure(dose, effect, control, drug, pvalue(test), rng)
save_figure(fig, joinpath(out, "fig_jl"))
write_stats_report(joinpath(out, "fig_jl_stats.md"), "Figure 1",
    Dict("a" => nothing,
         "b" => [(test = "Welch t-test", what = "control vs drug", statistic = test.t,
                  p = pvalue(test), n = length(control) + length(drug))]),
    ["a", "b"])
```

```r
save_figure <- function(plot, stem) {
  for (ext in c("png", "pdf")) {
    ggsave(paste0(stem, ".", ext), plot, width = 8, height = 3.5, dpi = 300)
  }
}

out <- commandArgs(trailingOnly = TRUE)[1]
test <- t.test(control, drug)  # Welch by default
save_figure(compose_figure(dose, effect, control, drug, test$p.value), file.path(out, "fig_r"))
write_stats_report(file.path(out, "fig_r_stats.md"), "Figure 1",
  list(a = NULL,
       b = list(list(test = "Welch t-test", what = "control vs drug",
                     statistic = unname(test$statistic), p = test$p.value, n = 24L))),
  panels = c("a", "b"))
```

## Ideas without a code example

- **A drag-to-position editor.** sciplotlib includes a GUI/poster editor for
  moving labels and colour bars by hand and saving the moves, instead of
  re-prompting an agent for "a bit to the left". It is an interactive,
  desktop-window tool tied to matplotlib, so there is no sensible short
  equivalent in Julia or R; use his library if you want it. Remember that a
  hand-moved figure is no longer produced by code alone, so keep the saved
  offsets in the repo.
- **"No-nos" written for LLMs.** His `CLAUDE.md` and `llms.txt` list what an
  agent keeps getting wrong, learned the hard way. The ones worth copying into
  your own project instructions are: text overlapping a line or dot (idea 5);
  an annotation or bracket placed outside the axis limits, so it is silently
  not drawn (idea 4); calling `tight_layout` or `subplots_adjust` inside a
  single-panel function, which breaks the figure it is later placed in
  (idea 6); and setting font sizes in individual calls when a style does it
  once (idea 1). A short list of failures observed in your own project is more
  useful than a long generic one.

## Not decided here

Lab-wide fonts, palette, per-plot-type recipes and personal style guides are
open (issue #11) and need the lab's agreement. His "tim-modern" style
(frameless, soft near-black text, a colour-blind-safe cycle) is one
worked example of a house style if you want something to start from.

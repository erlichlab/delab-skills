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
"Putting it together" block last). Each language draws its own random data,
so the three figures and their p-values are not comparable with each other.
Python needs `matplotlib`, `numpy` and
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
from matplotlib.collections import LineCollection, PathCollection
from matplotlib.path import Path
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
shown. **This only works if the first and last tick bracket the data.**
Otherwise the axis line stops short of points that are drawn. So choose ticks
that cover the data (`covering_ticks` below does, on a round step), and let the
helper raise if they do not, or if the axis has no ticks at all (principle 9).
Do not shorten the axis of a categorical variable: the category positions are
not a data range, so leave that axis full length (the Python and R helpers
below take a choice of axes; the short Julia one always shortens both, so its
panel b x axis ends at the two categories).

In matplotlib, call `end_axes_at_ticks` after the data are drawn and the ticks
set, since it reads both.

```python
def covering_ticks(values, step):
    """Ticks every `step`, from just below min(values) to just above max(values)."""
    lo = np.floor(np.min(values) / step) * step
    hi = np.ceil(np.max(values) / step) * step
    return np.arange(lo, hi + step / 2, step)


def end_axes_at_ticks(ax, spines=("bottom", "left")):
    """Shorten the chosen spines to span the first to last tick.

    Raises if an axis has no tick in view, or if its data reach beyond the
    end ticks (the spine would stop short of the data).
    """
    axes = {
        "bottom": (ax.xaxis, ax.get_xlim(), ax.dataLim.intervalx),
        "left": (ax.yaxis, ax.get_ylim(), ax.dataLim.intervaly),
    }
    for spine in spines:
        axis, (lo, hi), (data_lo, data_hi) = axes[spine]
        ticks = [t for t in axis.get_majorticklocs() if lo <= t <= hi]
        if not ticks:
            raise ValueError(f"{spine} axis has no ticks in view; set ticks first")
        if data_lo < min(ticks) - 1e-9 or data_hi > max(ticks) + 1e-9:
            raise ValueError(
                f"{spine} axis: data span {data_lo:.3g} to {data_hi:.3g} but ticks "
                f"span {min(ticks):.3g} to {max(ticks):.3g}; use ticks that cover the data")
        ax.spines[spine].set_bounds(min(ticks), max(ticks))
    return ax
```

As far as we know Makie spines cannot be shortened, so the Julia version hides
them and draws the two lines itself, with limits set from the ticks (`pad`
is the margin beyond the end ticks, as a fraction of the tick range, for x
and y). The caller sets the ticks on the axis and passes the same positions
and the data they must cover.

```julia
covering_ticks(values, step) =
    floor(minimum(values) / step) * step:step:ceil(maximum(values) / step) * step

function end_axes_at_ticks!(ax, xticks, yticks; xdata, ydata, pad = (0.05, 0.05))
    for (name, ticks, data) in (("x", xticks, xdata), ("y", yticks, ydata))
        isempty(ticks) && error("$name axis has no ticks")
        if minimum(data) < first(ticks) || maximum(data) > last(ticks)
            error("$name axis: data span $(extrema(data)) but ticks span " *
                  "$((first(ticks), last(ticks))); use ticks that cover the data")
        end
    end
    xspan, yspan = last(xticks) - first(xticks), last(yticks) - first(yticks)
    xlo, ylo = first(xticks) - pad[1] * xspan, first(yticks) - pad[2] * yspan
    hidespines!(ax, :l, :b)
    limits!(ax, xlo, last(xticks) + pad[1] * xspan, ylo, last(yticks) + pad[2] * yspan)
    lines!(ax, [first(xticks), last(xticks)], [ylo, ylo]; color = :black, linewidth = 3)
    lines!(ax, [xlo, xlo], [first(yticks), last(yticks)]; color = :black, linewidth = 3)
    return ax
end
```

ggplot2 (3.5.0 or later) can cap the axis lines at the end ticks
(`guide_axis(cap = "both")`). It does not check that the ticks cover the data,
so the helper builds the plot to check that, and the scale needs `limits` set
to the tick range or the outer ticks are dropped:

```r
covering_breaks <- function(values, step) {
  seq(floor(min(values) / step) * step, ceiling(max(values) / step) * step, by = step)
}

end_axes_at_ticks <- function(plot, axes = c("x", "y")) {
  built <- ggplot_build(plot)
  panel <- built$layout$panel_params[[1]]
  scales <- list(x = built$layout$panel_scales_x[[1]], y = built$layout$panel_scales_y[[1]])
  for (a in axes) {
    breaks <- panel[[a]]$breaks
    breaks <- breaks[!is.na(breaks)]  # breaks outside the scale limits are NA
    if (length(breaks) == 0) stop(a, " axis has no ticks in view")
    data_range <- scales[[a]]$range$range
    if (data_range[1] < min(breaks) - 1e-9 || data_range[2] > max(breaks) + 1e-9) {
      stop(sprintf("%s axis: data span %.3g to %.3g but ticks span %.3g to %.3g; ",
                   a, data_range[1], data_range[2], min(breaks), max(breaks)),
           "use ticks that cover the data")
    }
  }
  cap <- function(a) if (a %in% axes) "both" else "none"
  plot + guides(x = guide_axis(cap = cap("x")), y = guide_axis(cap = cap("y")))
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
    ax.set_yticks(covering_ticks(effect, 5))
    return end_axes_at_ticks(ax)
```

```julia
function plot_dose_response!(ax, dose, effect)
    scatter!(ax, dose, effect; markersize = 10, color = (:black, 0.5))
    ax.xlabel = "Dose (mg/kg)"
    ax.ylabel = "Effect (% change in P(correct))"
    xt, yt = sort(unique(dose)), covering_ticks(effect, 5)
    ax.xticks, ax.yticks = xt, yt
    return end_axes_at_ticks!(ax, xt, yt; xdata = dose, ydata = effect)
end
```

```r
plot_dose_response <- function(dose, effect) {
  yt <- covering_breaks(effect, 5)
  plot <- ggplot(data.frame(dose, effect), aes(dose, effect)) +
    geom_point(size = 3, alpha = 0.5) +
    scale_x_continuous(breaks = unique(dose)) +
    scale_y_continuous(breaks = yt, limits = range(yt)) +
    labs(x = "Dose (mg/kg)", y = "Effect (% change in P(correct))")
  end_axes_at_ticks(plot)
}
```

## 4. Significance brackets

A bracket over the two groups with stars (or an exact p-value) puts the test
result where the eye is, but only if the test is real: draw the bracket from
a p-value you computed, never from a hand-typed label. Give the bracket room
(the axis ticks and limits must reach above it, with space for its label, or
it is cut off or out of view) and keep the label clear of the line (see
idea 5).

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
    return ax


def plot_group_comparison(ax, control, drug, p, rng):
    """Draw each subject faintly, the group mean bold, and a bracket for p."""
    for x, values in enumerate((control, drug)):
        ax.scatter(np.full(values.size, x) + rng.uniform(-0.1, 0.1, values.size),
                   values, s=40, alpha=0.5, color="black")
        ax.hlines(values.mean(), x - 0.25, x + 0.25, color="black", lw=2)
    ax.set_xticks([0, 1], ["Control", "Drug"])
    ax.set_ylabel("Effect (% change in P(correct))")
    ax.set_xlim(-0.6, 1.6)
    y_bracket = max(control.max(), drug.max()) + 1
    add_bracket(ax, 0, 1, y_bracket, p)
    # + 3: room above the bracket for its label
    ax.set_yticks(covering_ticks(np.r_[control, drug, y_bracket + 3], 5))
    return end_axes_at_ticks(ax, spines=("left",))  # categories: x axis stays full length
```

Recent Makie ships `bracket!` (checked with 0.15.17; check your version if it
is missing):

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
    ax.ylabel = "Effect (% change in P(correct))"
    y_bracket = maximum(vcat(control, drug)) + 2
    add_bracket!(ax, 0, 1, y_bracket, p)
    xt = [0, 1]
    ydata = [vcat(control, drug); y_bracket + 3]  # + 3: room above the bracket for its label
    yt = covering_ticks(ydata, 5)
    ax.xticks, ax.yticks = (xt, ["Control", "Drug"]), yt
    # xdata is the category positions; the jitter and mean bars are decoration, so
    # pad x out to cover them
    return end_axes_at_ticks!(ax, xt, yt; xdata = xt, ydata = ydata, pad = (0.6, 0.05))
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
  df <- data.frame(group = rep(c("Control", "Drug"), times = c(length(control), length(drug))),
                   effect = c(control, drug))
  y_bracket <- max(df$effect) + 1
  yt <- covering_breaks(c(df$effect, y_bracket + 3), 5)  # + 3: room above the bracket for its label
  plot <- ggplot(df, aes(group, effect)) +
    geom_point(alpha = 0.5, size = 3, position = position_jitter(width = 0.1, height = 0, seed = 1)) +
    stat_summary(fun = mean, geom = "errorbar", aes(ymin = after_stat(y), ymax = after_stat(y)),
                 width = 0.5, linewidth = 1.2) +
    add_bracket(1, 2, y_bracket, p) +
    scale_y_continuous(breaks = yt, limits = range(yt)) +
    labs(x = NULL, y = "Effect (% change in P(correct))")
  end_axes_at_ticks(plot, axes = "y")  # categories: x axis stays full length
}
```

## 5. Check that text does not collide with data

Text sitting on a line or dot is the commonest plotting mistake, it is easy
to miss on screen, and it is the kind of thing a code-writing agent produces
and cannot see. Measure it instead: after the layout is final, compare each
text's bounding box with the other texts, the lines and the scatter points,
and **raise** (principle 9) if any overlap. The bracket label in idea 4 sits
3 pt above its line so that this check passes.

This is a heuristic, not a proof of a clean figure. It covers text drawn with
`ax.text` or `ax.annotate` against other such text, `Line2D` lines
(`ax.plot`, `axhline`, `axvline`), `hlines`/`vlines`, and the marker discs of
`ax.scatter`. It does **not** cover bars, `fill_between`, images, annotation
arrows, tick labels, `fig.text`, or text of other axes. Always also look at
the render.

```python
def text_text_overlaps(texts, boxes):
    """Pairs of texts whose boxes overlap."""
    return [(a.get_text(), b.get_text())
            for i, (a, abox) in enumerate(zip(texts, boxes))
            for b, bbox in zip(texts[i + 1:], boxes[i + 1:])
            if abox.overlaps(bbox)]


def text_line_overlaps(ax, texts, boxes):
    """(text, "a line") for texts crossed by a Line2D or an hlines/vlines segment."""
    paths = [line.get_path().transformed(line.get_transform()) for line in ax.lines]
    for coll in ax.collections:
        if isinstance(coll, LineCollection):
            paths += [Path(ax.transData.transform(seg)) for seg in coll.get_segments()]
    return [(t.get_text(), "a line") for t, box in zip(texts, boxes)
            if any(path.intersects_bbox(box, filled=False) for path in paths)]


def text_point_overlaps(ax, texts, boxes):
    """(text, "a point") for texts that cover a scatter marker."""
    found = []
    for coll in (c for c in ax.collections if isinstance(c, PathCollection)):
        radius = 0.5 * np.sqrt(coll.get_sizes().max()) * ax.figure.dpi / 72
        points = ax.transData.transform(coll.get_offsets())
        found += [(t.get_text(), "a point") for t, box in zip(texts, boxes)
                  if any(box.padded(radius).contains(x, y) for x, y in points)]
    return found


def check_text_collisions(ax, pad_pt=1.0):
    """Raise if ax.text/annotate text overlaps other text, a line or a scatter point."""
    fig = ax.figure
    fig.canvas.draw()  # a layout that is not final gives wrong boxes
    renderer = fig.canvas.get_renderer()
    texts = list(ax.texts)
    boxes = [t.get_window_extent(renderer).padded(pad_pt * fig.dpi / 72) for t in texts]
    found = (text_text_overlaps(texts, boxes)
             + text_line_overlaps(ax, texts, boxes)
             + text_point_overlaps(ax, texts, boxes))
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
def compose_figure(dose, effect, control, drug, p, rng):
    fig, axes = plt.subplot_mosaic([["a", "b"]], figsize=(8, 3.5), layout="constrained")
    plot_dose_response(axes["a"], dose, effect)
    plot_group_comparison(axes["b"], control, drug, p, rng)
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
missing one. Each entry carries the test name, what was compared, the
formatted test result (for example `"t = -9.90"`, so any statistic fits), the
p-value and n.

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
            lines.append(f"- {e['test']}: {e['what']}, {e['result']}, "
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
                println(io, "- $(e.test): $(e.what), $(e.result), ",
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
      lines <- c(lines, sprintf("- %s: %s, %s, p = %.2g, n = %d",
                                e$test, e$what, e$result, e$p, e$n))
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
    fig = compose_figure(dose, effect, control, drug, p, rng)
    save_figure(fig, f"{out}/fig_py")
    write_stats_report(f"{out}/fig_py_stats.md", "Figure 1", {
        "a": None,
        "b": [{"test": "Welch t-test", "what": "control vs drug", "result": f"t = {t:.2f}",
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
         "b" => [(test = "Welch t-test", what = "control vs drug",
                  result = "t = $(round(test.t; digits = 2))", p = pvalue(test), n = length(control) + length(drug))]),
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
                     result = sprintf("t = %.2f", test$statistic), p = test$p.value,
                     n = length(control) + length(drug)))),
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

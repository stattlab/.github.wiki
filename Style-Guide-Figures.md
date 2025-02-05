* All figures need to be made with python/matplotlib 
* All figures should be made in one of two dimensions: 
  * single-column figure: 3.25" wide 
  * double-column figure: 7" wide
  * height can be adjusted as needed, default starting point should be 3.25" x 2.0"
  * always import a representative figure into a one- or two-column LaTeX document to check formatting, size, font-size etc. before proceeding.
* Export as both pdf and png. For any print-quality or publication ready figures use pdf. 
* Labels:
  * Axes: write out in words (not variables) if space allows 
  * Give (reduced) units in parentheses like so $[\sigma]$ or $[nm]$
  * Include a clear legend without boxes or shadows
* Colors:
  * Black, red, blue, dark (NOT light) green preferred - bold colors with strong contrast
  * Use consistent color scheme for entire project  
  * Keep colorblindness in mind
* Points vs. lines:
  * Discrete data points -> plot as points
  * Include error bars whenever possible
  * Fits or Theory -> plot as lines
* Fonts:
  * About 10 pt (about the same as fontsize of text in paper/poster/presentation)
  * No bold or italic (unless there is an explicit reason)
* Line widths:
  * Figure axes: 1pt 
  * Plot: 1pt
* Tick marks:
  * Point inward on all sides of plot, use at least 3 major ticks per axis, and about 5 minor ticks between major ticks.
  * Box around plot, i.e., axis on all four sides. 
  * Background of plot should be clear, no grid (unless there is a good reason for marking specific things in the background).
* Log-log plots:
  * Make decades equal on x and y axes whenever possible


# Matplotlib Style File 

https://matplotlib.org/stable/users/explain/customizing.html


Define standard style in matplotlib by putting your default settings into a style file, for example `stattlab.mplstyle`, which then can be imported into any scripts by
```
import matplotlib.pyplot as plt
plt.style.use(['./path-to/stattlab.mplstyle'])
``` 

`stattlab.mplstyle` file content: 
```
### LINES
lines.linewidth : 1
lines.markersize : 3

### FONT
font.family : sans-serif
font.size : 10
font.sans-serif :  Arial
text.usetex : False
mathtext.fontset : cm

### AXES
axes.linewidth : 1
axes.labelsize : 10
axes.labelpad : 2
axes.formatter.limits: -3,4
# red, blue, green, orange, purple, pink, gold, grey, black
axes.prop_cycle : cycler(color=['cc0000','0000cc','009900','ff8000','6f00ff','e500e5','e5c100','858585','000000'])

## TICKS
xtick.top : True
xtick.bottom : True
xtick.labelsize : 9
xtick.minor.visible : True
xtick.direction : in

ytick.left : True
ytick.right : True
ytick.labelsize : 9
ytick.minor.visible : True
ytick.direction : in

## LEGEND
legend.frameon : False
legend.fontsize : 10
legend.handletextpad : 0.2
legend.handlelength : 1.8
legend.columnspacing : 1
legend.labelspacing : 0.3
legend.borderpad : 0.2

## FIGURE
figure.figsize : 3.25, 2.0
figure.autolayout: True

## SAVING FIGURES
savefig.bbox : tight
savefig.pad_inches : 0.05

```
All settings and the default values can be found here: https://matplotlib.org/stable/users/explain/customizing.html#the-matplotlibrc-file
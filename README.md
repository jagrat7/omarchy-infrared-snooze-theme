# Infrared Snooze

A warm dimmed, dark Omarchy theme made to help you wind down before bed.


![Infrared Snooze](preview.png)

<p align="center"><sub><i>If you found this useful, a ⭐ helps others find it.</i></sub></p>





## Why red and dim?

Your body clock is most sensitive to blue light, around 460 to 480 nm, and
much less to red ([Brainard 2001](https://doi.org/10.1523/JNEUROSCI.21-16-06405.2001)).
But colour alone isn't enough: a warmer screen at full brightness still
suppresses melatonin ([Nagare 2019](https://doi.org/10.1177/1477153517748189)),
so the theme is kept dim too.

Pair it with the [Darky](https://github.com/jagrat7/mehiel.darky) plugin to
have the theme auto apply close to your bedtime.


## Install

`omarchy theme install` skips `.lua` files in git-installed themes for safety, so you lose the Hyprland look, slow animations, custom Neovim theme and gum prompt colours. Clone and link the repo instead to get the full theme.

### Clone and link

```bash
mkdir -p ~/custom-themes
git clone https://github.com/jagrat7/omarchy-infrared-snooze-theme ~/custom-themes/infrared-snooze
ln -sT ~/custom-themes/infrared-snooze ~/.config/omarchy/themes/infrared-snooze
omarchy theme set infrared-snooze
```
Or use [theme-link](https://github.com/ministry-of-taste/theme-link)


### Official way (skips the Lua files)
```bash
omarchy theme install https://github.com/jagrat7/omarchy-infrared-snooze-theme
```
## Wallpapers

<table align="center">
  <tr>
    <td><img src="backgrounds/01-sleeping-totoro.png" width="240" height="135" alt="Sleeping Totoro"></td>
    <td><img src="backgrounds/02-sky-over-pines.jpg" width="240" height="135" alt="Red sky over pines"></td>
    <td><img src="backgrounds/03-moon-village.png" width="240" height="135" alt="Red moon village"></td>
  </tr>
</table>
<table align="center">
  <tr>
    <td><img src="backgrounds/04-nebula.jpg" width="240" height="135" alt="Red nebula"></td>
    <td><img src="backgrounds/05-calcifer.png" width="240" height="135" alt="Calcifer"></td>
  </tr>
</table>

The Sleeping Totoro wallpaper has an 8-second intro. Omarchy plays it once when you log in or switch to the theme, then leaves the still wallpaper in place. Turn intros off with `omarchy theme bg intro disable`.

## In the terminal

<table align="center">
  <tr>
    <td align="center"><a href="docs/nvim.png"><img src="docs/nvim.png" width="420" alt="Neovim"></a><br><sub>Neovim</sub></td>
    <td align="center"><a href="docs/btop.png"><img src="docs/btop.png" width="420" alt="btop"></a><br><sub>btop</sub></td>
  </tr>
</table>

## Vesktop

<a href="docs/vesktop.webp"><img src="docs/vesktop.webp" width="100%" alt="Vesktop"></a>

## Palette

<img src="docs/palette.svg" width="100%" alt="Infrared Snooze palette">

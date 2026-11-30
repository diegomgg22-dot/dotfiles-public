# dotfiles · Ayanami-Rei (Mine)

Mi configuración de **CachyOS + Hyprland + Noctalia**.
Terminal minimalista con prompt en pastillas, Spotify con look de terminal y reproductor con letras sincronizadas en la barra.

![Escritorio](screenshots/escritorio.png)

---

## Componentes

| Parte | Programa |
|---|---|
| Distro | CachyOS |
| Compositor | Hyprland **0.55+** (configuración en **Lua**) |
| Shell de escritorio | Noctalia v5 |
| Terminal | kitty |
| Shell | fish |
| Prompt | Starship |
| Fuente | JetBrainsMono Nerd Font |
| Spotify | Spicetify + tema **Text** |
| Reproductor | Plugin **Media Lyrics** de Noctalia |
| Visualizador | cava |
| Fondos | awww / mpvpaper / waypaper |

---

## Capturas

| Terminal | Spotify | Reproductor |
|---|---|---|
| ![](screenshots/terminal.png) | ![](screenshots/spotify.png) | ![](screenshots/reproductor.png) |

---

## Instalación

> ⚠️ **Haz respaldo de tu configuración antes de empezar.** Estos archivos reemplazan los tuyos.

### 1. Paquetes

```fish
sudo pacman -S hyprland kitty fish starship ttf-jetbrains-mono-nerd \
               spotify-launcher cava easyeffects git
yay -S spicetify-cli
```

Instala **Noctalia** siguiendo las instrucciones de [noctalia.dev](https://noctalia.dev).

### 2. Respaldo de tu configuración actual

```fish
for d in hypr kitty fish noctalia spicetify cava
    test -d ~/.config/$d; and cp -r ~/.config/$d ~/.config/$d.bak
end
test -f ~/.config/starship.toml; and cp ~/.config/starship.toml ~/.config/starship.toml.bak
```

### 3. Clonar y copiar

```fish
git clone https://github.com/diegomgg22-dot/dotfiles-public.git ~/dotfiles-public
cp -r ~/dotfiles-public/.config/* ~/.config/
```

### 4. Ajustar tu usuario

Algunas rutas quedaron como `/home/TU_USUARIO`. Cámbialas por la tuya:

```fish
grep -rlI TU_USUARIO ~/.config | xargs -r sed -i "s|/home/TU_USUARIO|$HOME|g"
```

### 5. Quitar el saludo de fish

```fish
set -U fish_greeting
```

### 6. Spotify con Spicetify

Abre Spotify una vez y ciérralo. Luego ejecuta:

```fish
spicetify config spotify_path ~/.local/share/spotify-launcher/install/usr/share/spotify
spicetify config prefs_path ~/.config/spotify/prefs
spicetify config current_theme text color_scheme Spotify
spicetify backup apply
```

> `spotify-launcher` actualiza Spotify solo. Si un día el tema desaparece, ejecuta `spicetify backup apply`.

### 7. Reproductor en la barra (Noctalia)

1. **Ajustes → Complementos**: instala y activa **Media Lyrics**.
2. **Ajustes → Barra**: agrega el widget de Media Lyrics.
3. En el engrane del plugin, pon **Panel size** en **Medium (520)**.

### 8. Reinicia la sesión

Cierra sesión y vuelve a entrar. Listo.

---

## Atajos destacados

| Atajo | Acción |
|---|---|
| `Super + A` | Abrir el reproductor (Media Lyrics) |

El resto de los atajos está en `.config/hypr/config/binds.lua`.

---

## Personalización rápida

| Quiero… | Archivo | Qué cambiar |
|---|---|---|
| Spotify más o menos transparente | `hypr/config/windowrules.lua` | `opacity = "0.85 override 0.85 override"` |
| Más o menos desenfoque | `hypr/config/decorations.lua` | `blur.size` y `blur.passes` |
| Colores del prompt | `starship.toml` | `#c8ccd4` (pastillas) y `#89b4fa` (git) |
| Otro esquema de Spotify | terminal | `spicetify config color_scheme Nord` + `spicetify apply` |
| Más espacio entre líneas | `kitty/kitty.conf` | `modify_font cell_height 115%` |

---

## Créditos

- [Spicetify](https://spicetify.app) y el tema [Text](https://github.com/spicetify/spicetify-themes/tree/master/text)
- [Noctalia](https://noctalia.dev) y el plugin Media Lyrics de **tranzem**
- Shaders de cava por **rezky_nightky**
- Fondos de [eljangus/wallpapers](https://github.com/eljangus/wallpapers)
- Configuración base de [CachyOS](https://cachyos.org)

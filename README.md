# Waybar - Configuración con Pomodoro Timer

Configuración personalizada de Waybar para Hyprland con temporizador Pomodoro integrado.

## ✨ Características

- 🍅 **Timer Pomodoro** integrado con ciclos automáticos
- 🎨 Tema personalizado con efectos de cristal translúcido
- 🎵 Integración con reproductores multimedia (playerctl)
- 💜 Esquema de colores morado (`#cba6f7`)
- 🔔 Notificaciones y alertas sonoras

## 📋 Estructura

```
~/.config/waybar/
├── config          # Configuración principal
├── style.css       # Estilos personalizados
├── scripts/
│   └── pomo.sh    # Script del temporizador Pomodoro
└── README.md       # Este archivo
```

## 🍅 Pomodoro Timer

### Funcionamiento

El temporizador implementa la técnica Pomodoro con la siguiente estructura:

- **Trabajo**: 25 minutos (4 rondas)
- **Descanso corto**: 5 minutos (después de cada ronda)
- **Descanso largo**: 15 minutos (después de 4 rondas)

### Uso

- **Click izquierdo**: Iniciar el temporizador
- **Click derecho**: Detener el temporizador

### Estados visuales

| Estado | Icono | Color | Descripción |
|--------|-------|-------|-------------|
| Inactivo | 󱎫 | Gris `#6c7086` | Timer detenido |
| Trabajo |  | Morado `#cba6f7` | Sesión de enfoque |
| Descanso corto | 󱐋 | Verde `#a6e3a1` | Pausa breve |
| Descanso largo | 󰔟 | Verde `#a6e3a1` | Pausa extendida |

### Notificaciones

El script envía notificaciones al cambiar de fase:
- Inicio de cada ronda de trabajo
- Descansos cortos (cada 25 min)
- Descanso largo (después de completar 4 rondas)

## 📦 Módulos Configurados

### Izquierda
- `custom/pomo` - Timer Pomodoro
- `hyprland/workspaces` - Espacios de trabajo
- `custom/media` - Control multimedia

### Centro
- `hyprland/window` - Ventana activa

### Derecha
- `idle_inhibitor` - Inhibidor de suspensión
- `pulseaudio` - Control de audio
- `network` - Estado de red
- `cpu` - Uso de CPU
- `memory` - Uso de memoria
- `keyboard-state` - Estado del teclado
- `clock` - Reloj
- `tray` - Bandeja del sistema
- `custom/power` - Menú de apagado

## 🎨 Personalización

### Modificar tiempos del Pomodoro

Edita las variables en [scripts/pomo.sh](scripts/pomo.sh):

```bash
WORK_TIME=1500    # 25 min (en segundos)
SHORT_BREAK=300   # 5 min
LONG_BREAK=900    # 15 min
```

### Cambiar colores

Modifica los colores en [style.css](style.css):

```css
color: #cba6f7;  /* Color principal */
background: rgba(19,62,124, 1);  /* Fondo de módulos */
```

## 🔧 Dependencias

- `waybar` - Barra de estado
- `playerctl` - Control multimedia
- `notify-send` (libnotify) - Notificaciones
- `paplay` (pulseaudio-utils) - Reproducción de sonidos
- Nerd Font (JetBrainsMono recomendado)

### Instalación en Arch Linux

```bash
sudo pacman -S waybar playerctl libnotify pulseaudio-utils
yay -S ttf-jetbrains-mono-nerd
```

## 🚀 Instalación

1. Clonar o copiar los archivos en `~/.config/waybar/`
2. Hacer el script ejecutable:
   ```bash
   chmod +x ~/.config/waybar/scripts/pomo.sh
   ```
3. Recargar Waybar:
   ```bash
   killall waybar && waybar &
   ```

## 🎯 Tips

- El temporizador se ejecuta en segundo plano y persiste entre recargas de Waybar
- Los archivos de estado se guardan en `/tmp/` y se limpian automáticamente
- Puedes pausar el temporizador con click derecho y reiniciarlo con click izquierdo
- El sonido de alerta usa el tema de sonidos de Freedesktop

## 📝 Notas

- La configuración está optimizada para Hyprland
- Los tooltips muestran el tiempo restante y la fase actual
- El sistema de rondas se reinicia automáticamente después del descanso largo

---

**Última actualización**: Marzo 2026
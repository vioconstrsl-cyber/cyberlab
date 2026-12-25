LAB_DIR="$HOME/max-blueteam-cyberlab"
OUT_ARCHIVE="/tmp/max-blueteam-cyberlab-compartir.tar.gz"

mkdir -p "$LAB_DIR"/{audit,hardening,docs,practicas,browser_profile_brave}

# 1. .gitignore
cat <<'EOF' > "$LAB_DIR/.gitignore"
*.log
*.tmp
*.pcap
*.pcapng
*.mem
*.raw
*.env
*.pem
*.key
__pycache__/
browser_profile_brave/
practicas/*.pcap
practicas/*.pcapng
practicas/*.mem
practicas/*.raw
EOF

# 2. Auditoría base de solo lectura
cat <<'EOF' > "$LAB_DIR/audit/01_base_check.sh"
#!/usr/bin/env bash
set -euo pipefail

echo "=== SISTEMA Y ESCRITORIO ==="
cat /etc/os-release 2>/dev/null | head -n 5 || true
echo "Escritorio: ${XDG_CURRENT_DESKTOP:-desconocido}"

echo -e "\n=== CORTAFUEGOS Y PUERTOS (LECTURA) ==="
systemctl is-active nftables 2>/dev/null || true
ss -tulnp 2>/dev/null || true

echo -e "\n=== HERRAMIENTAS BLUE TEAM DISPONIBLES ==="
for t in exiftool mat2 keepassxc tcpdump nc traceroute clamscan rkhunter ufw aa-status arp-scan lynis ipcalc wireshark debsums fail2ban-client brave-browser; do
    if command -v "$t" >/dev/null 2>&1; then
        echo "[OK]    $t"
    else
        echo "[FALTA] $t"
    fi
done
EOF
chmod +x "$LAB_DIR/audit/01_base_check.sh"

# 3. Guía HTML local del laboratorio
cat <<'EOF' > "$LAB_DIR/docs/inicio_lab.html"
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>MAX Blue Team CyberLab — Guía de Inicio</title>
  <style>
    body { font-family: system-ui, sans-serif; background: #0b192c; color: #e2e8f0; margin: 2rem; line-height: 1.5; }
    h1, h2 { color: #38bdf8; }
    .card { background: #13294b; border: 1px solid #1e3a8a; border-radius: 8px; padding: 1rem 1.25rem; margin-bottom: 1rem; }
    .verde { color: #34d399; font-weight: bold; }
    .amarillo { color: #fbbf24; font-weight: bold; }
    .rojo { color: #f87171; font-weight: bold; }
    code { background: #091322; padding: 0.15rem 0.35rem; border-radius: 4px; color: #7dd3fc; }
  </style>
</head>
<body>
  <h1>MAX Blue Team CyberLab</h1>
  <p>Entorno defensivo y no destructivo para <strong>MAX / Debian 13 (Trixie) con GNOME</strong>. Respeta Firefox ESR, Chromium y los servicios de aula.</p>
  <div class="card">
    <h2>Semáforo de Seguridad por Niveles</h2>
    <ul>
      <li><span class="verde">Nivel 1 (Verde):</span> Higiene digital, privacidad y comprobaciones básicas de red.</li>
      <li><span class="amarillo">Nivel 2 (Amarillo):</span> Puertos en escucha, cortafuegos (<code>nftables</code>/<code>ufw</code>) y políticas de navegador.</li>
      <li><span class="amarillo">Nivel 3 (Amarillo):</span> Auditoría defensiva y <em>hardening</em> (<code>lynis</code>, <code>debsums</code>, <code>aa-status</code>, <code>clamscan</code>, <code>rkhunter</code>).</li>
      <li><span class="rojo">Nivel 4 (Rojo):</span> Conceptos SOC/DFIR y análisis aislado (solo en entornos o muestras controladas, nunca en redes de aula).</li>
    </ul>
  </div>
  <div class="card">
    <h2>Carpeta de Prácticas</h2>
    <p>Trabaja tus ejercicios dentro de <code>~/max-blueteam-cyberlab/practicas</code> usando primero comandos de solo lectura.</p>
  </div>
</body>
</html>
EOF

# 4. Política gestionada para Brave (si se dispone de sudo)
if command -v sudo >/dev/null 2>&1; then
    sudo mkdir -p /etc/brave/policies/managed
    cat <<'EOF' | sudo tee /etc/brave/policies/managed/max_cyberlab.json >/dev/null
{
  "PasswordManagerEnabled": false,
  "AutofillAddressEnabled": false,
  "AutofillCreditCardEnabled": false,
  "MetricsReportingEnabled": false,
  "BraveRewardsDisabled": true,
  "BraveWalletDisabled": true,
  "TorDisabled": true
}
EOF
fi

# 5. Lanzador de Brave aislado
cat <<'EOF' > "$LAB_DIR/abrir_brave_lab.sh"
#!/usr/bin/env bash
set -euo pipefail

LAB_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
BRAVE_PROFILE="$LAB_DIR/browser_profile_brave"
mkdir -p "$BRAVE_PROFILE"

if ! command -v brave-browser >/dev/null 2>&1; then
    echo "[ERROR] brave-browser no está instalado en este equipo."
    exit 1
fi

brave-browser \
    --user-data-dir="$BRAVE_PROFILE" \
    --no-first-run \
    --no-default-browser-check \
    --disable-sync \
    "file://$LAB_DIR/docs/inicio_lab.html" >/dev/null 2>&1 &
EOF
chmod +x "$LAB_DIR/abrir_brave_lab.sh"

# 6. Lanzador de terminal de prácticas con estética y prompt Blue Team
cat <<'EOF' > "$LAB_DIR/abrir_terminal_lab.sh"
#!/usr/bin/env bash
set -euo pipefail

LAB_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PRACTICE_DIR="$LAB_DIR/practicas"
RC_FILE="$PRACTICE_DIR/.blueteam_bashrc"
mkdir -p "$PRACTICE_DIR"

cat <<'RC' > "$RC_FILE"
if [ -f "$HOME/.bashrc" ]; then
    source "$HOME/.bashrc"
fi
export PS1="\[\033[1;38;5;45m\]🛡️ [BLUE-TEAM LAB]\[\033[0m\] \[\033[1;38;5;39m\]\u@max\[\033[0m\]:\[\033[38;5;42m\]\w\[\033[0m\]\$ "
printf "\033[1;38;5;45m=== 🛡️ MAX BLUE TEAM CYBERLAB • TERMINAL DE PRÁCTICAS ===\033[0m\n"
printf "\033[38;5;117m📂 Directorio de trabajo: %s\033[0m\n" "$(pwd)"
printf "\033[38;5;42m💡 Comandos seguros de inicio: ss -tulnp | resolvectl status | debsums -s\033[0m\n\n"
RC

PROF_ID=""
if command -v gsettings >/dev/null 2>&1 && command -v uuidgen >/dev/null 2>&1; then
    BASE_PATH="org.gnome.Terminal.Legacy.Profile:/org/gnome/terminal/legacy/profiles:/"
    EXISTING_LIST=$(gsettings get org.gnome.Terminal.ProfilesList list 2>/dev/null || echo "[]")
    for id in $(echo "$EXISTING_LIST" | tr -d "[]',"); do
        NAME=$(gsettings get "${BASE_PATH}:${id}/" visible-name 2>/dev/null | tr -d "'" || true)
        if [ "$NAME" = "BlueTeamLab" ]; then
            PROF_ID="$id"
            break
        fi
    done

    if [ -z "$PROF_ID" ]; then
        PROF_ID=$(uuidgen)
        NEW_LIST=$(python3 -c '
import sys, ast
raw, pid = sys.argv[1], sys.argv[2]
try:
    lst = ast.literal_eval(raw)
    if not isinstance(lst, list):
        lst = []
except Exception:
    lst = []
if pid not in lst:
    lst.append(pid)
print(lst)
' "$EXISTING_LIST" "$PROF_ID")
        gsettings set org.gnome.Terminal.ProfilesList list "$NEW_LIST" 2>/dev/null || true
    fi

    PROF_PATH="${BASE_PATH}:${PROF_ID}/"
    gsettings set "$PROF_PATH" visible-name "BlueTeamLab" 2>/dev/null || true
    gsettings set "$PROF_PATH" use-theme-colors false 2>/dev/null || true
    gsettings set "$PROF_PATH" background-color "#0b192c" 2>/dev/null || true
    gsettings set "$PROF_PATH" foreground-color "#e2e8f0" 2>/dev/null || true
fi

if command -v gnome-terminal >/dev/null 2>&1; then
    if [ -n "$PROF_ID" ]; then
        exec gnome-terminal \
            --profile="$PROF_ID" \
            --title="🛡️ MAX Blue Team CyberLab — Terminal de Prácticas" \
            --working-directory="$PRACTICE_DIR" \
            -- bash --rcfile "$RC_FILE" -i
    else
        exec gnome-terminal \
            --title="🛡️ MAX Blue Team CyberLab — Terminal de Prácticas" \
            --working-directory="$PRACTICE_DIR" \
            -- bash --rcfile "$RC_FILE" -i
    fi
elif command -v tilix >/dev/null 2>&1; then
    exec tilix --working-directory="$PRACTICE_DIR" -e "bash --rcfile '$RC_FILE' -i"
elif command -v xfce4-terminal >/dev/null 2>&1; then
    exec xfce4-terminal --title="🛡️ MAX Blue Team CyberLab — Terminal" --working-directory="$PRACTICE_DIR" -e "bash --rcfile '$RC_FILE' -i"
elif command -v kgx >/dev/null 2>&1; then
    exec kgx --working-directory="$PRACTICE_DIR"
elif command -v xterm >/dev/null 2>&1; then
    exec xterm -title "🛡️ MAX Blue Team CyberLab" -e "bash --rcfile '$RC_FILE' -i"
else
    cd "$PRACTICE_DIR"
    exec bash --rcfile "$RC_FILE" -i
fi
EOF
chmod +x "$LAB_DIR/abrir_terminal_lab.sh"

# 7. Menú interactivo con colores Blue Team e iconos
cat <<'EOF' > "$LAB_DIR/cyberlab_menu.sh"
#!/usr/bin/env bash
set -euo pipefail

LAB_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

RESET=$'\033[0m'
BOLD=$'\033[1m'
CYAN=$'\033[38;5;45m'
BLUE=$'\033[38;5;33m'
NAVY_BG=$'\033[48;5;17m'
GREEN=$'\033[38;5;42m'
AMBER=$'\033[38;5;214m'
RED=$'\033[38;5;203m'
SLATE=$'\033[38;5;246m'

while true; do
    echo ""
    echo "${NAVY_BG}${BOLD}${CYAN}=========================================================${RESET}"
    echo "${NAVY_BG}${BOLD}${CYAN}  🛡️  MAX BLUE TEAM CYBERLAB • CONSOLA DEFENSIVA       ${RESET}"
    echo "${NAVY_BG}${BOLD}${CYAN}=========================================================${RESET}"
    echo "  ${BOLD}${BLUE}1)${RESET} ${GREEN}🟢 [VERDE]${RESET}    🕵️ Nivel 1: Privacidad y red básica"
    echo "  ${BOLD}${BLUE}2)${RESET} ${AMBER}🟡 [AMARILLO]${RESET} 🌐 Nivel 2: Puertos, firewall y navegadores"
    echo "  ${BOLD}${BLUE}3)${RESET} ${AMBER}🟡 [AMARILLO]${RESET} 🔍 Nivel 3: Auditoría del sistema (Lynis/AppArmor)"
    echo "  ${BOLD}${BLUE}4)${RESET} ${RED}🔴 [ROJO]${RESET}     ☣️ Nivel 4: Info SOC/DFIR y herramientas aisladas"
    echo "  ${BOLD}${BLUE}5)${RESET} ${GREEN}🟢 [VERDE]${RESET}    🦁 Abrir Brave aislado (perfil CyberLab)"
    echo "  ${BOLD}${BLUE}6)${RESET} ${CYAN}🔵 [AZUL]${RESET}     💻 Abrir Terminal de Prácticas (Blue Team)"
    echo "  ${BOLD}${SLATE}0)${RESET} 🚪 Salir"
    echo ""
    read -rp "${CYAN}🛡️ Elige una opción [0-6]: ${RESET}" opt

    case "$opt" in
        1)
            echo -e "\n${BOLD}${GREEN}--- 🕵️ NIVEL 1: HIGIENE Y PRIVACIDAD ---${RESET}"
            resolvectl status 2>/dev/null | grep -iE 'DNSOverTLS|Current DNS|DNS Servers' || echo "${SLATE}resolvectl no activo o sin datos${RESET}"
            lsof /dev/video0 2>/dev/null || echo "${GREEN}[OK]${RESET} 📷 Cámara libre / sin uso detectado"
            for t in exiftool mat2 keepassxc traceroute ipcalc; do
                if command -v "$t" >/dev/null 2>&1; then
                    echo "  ${GREEN}[OK]${RESET}    $t"
                else
                    echo "  ${AMBER}[FALTA]${RESET} $t"
                fi
            done
            ;;
        2)
            echo -e "\n${BOLD}${AMBER}--- 🌐 NIVEL 2: TRÁFICO, FIREWALL Y NAVEGADORES ---${RESET}"
            echo "  ${CYAN}nftables:${RESET} $(systemctl is-active nftables 2>/dev/null || echo desconocido)"
            echo "  ${CYAN}ufw:${RESET}      $(systemctl is-active ufw 2>/dev/null || echo desconocido)"
            ss -tulnp 2>/dev/null || true
            for p in /etc/firefox/policies/policies.json \
                     /etc/chromium/policies/managed/max_cyberlab.json \
                     /etc/brave/policies/managed/max_cyberlab.json; do
                if [ -f "$p" ]; then
                    echo "  ${GREEN}[POLÍTICA]${RESET} $p"
                else
                    echo "  ${SLATE}[AUSENTE]${RESET}  $p"
                fi
            done
            ;;
        3)
            echo -e "\n${BOLD}${AMBER}--- 🔍 NIVEL 3: AUDITORÍA Y HARDENING ---${RESET}"
            for t in clamscan rkhunter debsums; do
                if command -v "$t" >/dev/null 2>&1; then
                    echo "  ${GREEN}[OK]${RESET}    $t"
                else
                    echo "  ${AMBER}[FALTA]${RESET} $t"
                fi
            done
            for s in lynis aa-status arp-scan fail2ban-client; do
                if [ -x "/usr/sbin/$s" ]; then
                    echo "  ${GREEN}[OK]${RESET}    /usr/sbin/$s ${SLATE}(requiere sudo para auditoría completa)${RESET}"
                elif [ -x "/sbin/$s" ]; then
                    echo "  ${GREEN}[OK]${RESET}    /sbin/$s ${SLATE}(requiere sudo para auditoría completa)${RESET}"
                else
                    echo "  ${AMBER}[FALTA]${RESET} $s"
                fi
            done
            ;;
        4)
            echo -e "\n${BOLD}${RED}--- ☣️ NIVEL 4: SOC, DFIR Y OFENSIVA (AISLADO) ---${RESET}"
            echo "  ${RED}!${RESET} No ejecutar en la red compartida del aula ni sobre equipos en producción."
            echo "  ${CYAN}*${RESET} Usar solo en entornos aislados o con ficheros de práctica (.pcap, .mem, muestras)."
            ;;
        5)
            bash "$LAB_DIR/abrir_brave_lab.sh"
            echo "${GREEN}[OK]${RESET} 🦁 Brave aislado lanzado en segundo plano."
            ;;
        6)
            bash "$LAB_DIR/abrir_terminal_lab.sh" >/dev/null 2>&1 &
            echo "${GREEN}[OK]${RESET} 💻 Terminal de prácticas Blue Team abierta."
            ;;
        0)
            echo "${CYAN}👋 Saliendo del MAX Blue Team CyberLab.${RESET}"
            break
            ;;
        *)
            echo "${RED}Opción no válida. Elige entre 0 y 6.${RESET}"
            ;;
    esac
done
EOF
chmod +x "$LAB_DIR/cyberlab_menu.sh"

# 8. Instalador portátil de accesos directos .desktop
cat <<'EOF' > "$LAB_DIR/instalar_accesos_lab.sh"
#!/usr/bin/env bash
set -euo pipefail

LAB_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
APPS_DIR="$HOME/.local/share/applications"
DESK_DIR="$(xdg-user-dir DESKTOP 2>/dev/null || echo "$HOME/Escritorio")"

mkdir -p "$APPS_DIR"

cat <<DESKTOP > "$APPS_DIR/max-cyberlab-menu.desktop"
[Desktop Entry]
Version=1.0
Type=Application
Name=🛡️ MAX Blue Team CyberLab
Comment=Consola defensiva por niveles para MAX / Debian
Exec=bash -c "\"$LAB_DIR/cyberlab_menu.sh\"; exec bash"
Icon=network-workgroup
Terminal=true
Categories=Education;Security;System;
StartupNotify=true
DESKTOP

cat <<DESKTOP > "$APPS_DIR/max-cyberlab-brave.desktop"
[Desktop Entry]
Version=1.0
Type=Application
Name=🦁 CyberLab - Brave Aislado
Comment=Abre Brave en perfil aislado para MAX Blue Team CyberLab
Exec=bash -c "\"$LAB_DIR/abrir_brave_lab.sh\""
Icon=security-high
Terminal=false
Categories=Education;Security;Network;
StartupNotify=true
DESKTOP

cat <<DESKTOP > "$APPS_DIR/max-cyberlab-terminal.desktop"
[Desktop Entry]
Version=1.0
Type=Application
Name=💻 CyberLab - Terminal Prácticas
Comment=Abre la terminal de prácticas Blue Team
Exec=bash -c "\"$LAB_DIR/abrir_terminal_lab.sh\""
Icon=utilities-terminal
Terminal=false
Categories=Education;Security;System;
StartupNotify=true
DESKTOP

chmod +x "$APPS_DIR"/max-cyberlab*.desktop

if [ -d "$DESK_DIR" ]; then
    cp "$APPS_DIR"/max-cyberlab*.desktop "$DESK_DIR/"
    chmod +x "$DESK_DIR"/max-cyberlab*.desktop
    if command -v gio >/dev/null 2>&1; then
        for f in "$DESK_DIR"/max-cyberlab*.desktop; do
            gio set "$f" metadata::trusted true 2>/dev/null || true
        done
    fi
fi

echo "[OK] Accesos directos instalados para: $LAB_DIR"
EOF
chmod +x "$LAB_DIR/instalar_accesos_lab.sh"
bash "$LAB_DIR/instalar_accesos_lab.sh"

# 9. Paquete portable listo para compartir o llevar a otras máquinas
tar -czf "$OUT_ARCHIVE" \
    -C "$(dirname "$LAB_DIR")" \
    --exclude="max-blueteam-cyberlab/.git" \
    --exclude="max-blueteam-cyberlab/browser_profile_brave" \
    --exclude="max-blueteam-cyberlab/*.log" \
    --exclude="max-blueteam-cyberlab/*.tmp" \
    --exclude="max-blueteam-cyberlab/practicas/*.pcap" \
    --exclude="max-blueteam-cyberlab/practicas/*.pcapng" \
    --exclude="max-blueteam-cyberlab/practicas/*.mem" \
    --exclude="max-blueteam-cyberlab/practicas/*.raw" \
    "$(basename "$LAB_DIR")"

echo "[OK] Nuevo MAX Blue Team CyberLab creado en $LAB_DIR y empaquetado en $OUT_ARCHIVE"

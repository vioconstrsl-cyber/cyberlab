LAB_DIR="$HOME/max-blueteam-cyberlab"

echo "=== 1. ENTORNO Y HERRAMIENTAS BASE ==="
grep -E '^(PRETTY_NAME|VERSION_ID)=' /etc/os-release 2>/dev/null || true
echo "Escritorio: ${XDG_CURRENT_DESKTOP:-desconocido}"
for cmd in bash tar curl python3 gnome-terminal brave-browser; do
    command -v "$cmd" >/dev/null 2>&1 && echo "[OK]    $cmd" || echo "[FALTA] $cmd"
done

echo -e "\n=== 2. ESTADO DE SERVICIOS CRÍTICOS ==="
for svc in nftables avahi-daemon cups; do
    echo "  $svc: $(systemctl is-active "$svc" 2>/dev/null || echo no-encontrado)"
done

echo -e "\n=== 3. DIRECTORIO ACTUAL DEL LAB ==="
ls -la "$LAB_DIR" 2>/dev/null || echo "[INFO] $LAB_DIR aún no existe"

LAB_DIR="$HOME/max-blueteam-cyberlab"

echo "=== 1. DIRECTORIO ACTUAL ==="
ls -ld "$LAB_DIR" 2>/dev/null || echo "[INFO] $LAB_DIR aún no existe"

echo -e "\n=== 2. HERRAMIENTAS Y NAVEGADORES ==="
for cmd in bash tar git brave-browser gnome-terminal; do
    if command -v "$cmd" >/dev/null 2>&1; then
        echo "[OK]    $cmd -> $(command -v "$cmd")"
    else
        echo "[FALTA] $cmd"
    fi
done

echo -e "\n=== 3. ESTADO DE CORTAFUEGOS Y POLÍTICA BRAVE ==="
systemctl is-active nftables 2>/dev/null || echo "nftables: no activo o no gestionado por systemd"
ls -la /etc/brave/policies/managed/max_cyberlab.json 2>/dev/null || echo "[INFO] Política max_cyberlab.json aún no creada"

# 📤 INSTRUCCIONES PARA DESPLEGAR EN GITHUB PAGES

## Paso 1: Crear un repositorio en GitHub

1. Abre [github.com](https://github.com) y loguéate
2. Crea un nuevo repositorio llamado: `ctv-homescreen-verben`
3. **No** inicialices con README (lo haremos nosotros)

## Paso 2: Subir los archivos

Desde tu terminal (en la carpeta `ctv-homescreen-verben`):

```bash
# Inicializar git
git init

# Agregar todos los archivos
git add .

# Hacer commit
git commit -m "Initial commit: CTV Home Screen One Pager"

# Conectar con el repositorio remoto
git remote add origin https://github.com/TUUSUARIO/ctv-homescreen-verben.git

# Cambiar a rama main (si es necesario)
git branch -M main

# Subir los archivos
git push -u origin main
```

## Paso 3: Activar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Click en **Settings** (Configuración)
3. En el menú izquierdo, ve a **Pages**
4. Bajo "Source", selecciona **main** y **/root**
5. Click en **Save**
6. Espera 1-2 minutos

## Paso 4: Tu URL estará lista

Verás un link como:
```
https://TUUSUARIO.github.io/ctv-homescreen-verben/
```

**¡Listo para compartir!**

---

## 📝 Actualizar en el futuro

Si necesitas hacer cambios:

```bash
# Hacer cambios a los archivos
# Luego:

git add .
git commit -m "Descripción de cambios"
git push
```

Los cambios se publicarán automáticamente en 1-2 minutos.

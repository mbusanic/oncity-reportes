# On City — Portal de Reportes

Portal interno de reportes para el equipo de On City Argentina.

## Cómo publicar en GitHub Pages (paso a paso)

### 1. Crear cuenta en GitHub
1. Entrá a https://github.com
2. Hacé clic en "Sign up"
3. Seguí los pasos (email, contraseña, nombre de usuario)
4. Verificá tu email

### 2. Crear el repositorio
1. Una vez logueado, hacé clic en el "+" arriba a la derecha → "New repository"
2. Nombre del repositorio: `oncity-reportes`
3. Dejalo en **Public**
4. Hacé clic en "Create repository"

### 3. Subir los archivos
1. En el repositorio vacío, hacé clic en "uploading an existing file"
2. Arrastrá todos los archivos de esta carpeta:
   - index.html
   - tablero_cm.html
   - cuadro_tv_dia.html
   - cuadro_tv_acumulado.html
3. Escribí un mensaje como "primer subida" y hacé clic en "Commit changes"

### 4. Activar GitHub Pages
1. Andá a Settings (engranaje arriba a la derecha del repo)
2. En el menú izquierdo, hacé clic en "Pages"
3. En "Source" seleccioná "Deploy from a branch"
4. En "Branch" seleccioná "main" y hacé clic en "Save"
5. Esperá 2-3 minutos

### 5. Tu link estará disponible en:
`https://TUNOMBREDEUSUARIO.github.io/oncity-reportes`

---

## Cómo subir archivos Excel para descarga

1. En tu repositorio de GitHub, creá una carpeta llamada `archivos`
2. Subí los Excel ahí
3. Editá el archivo `index.html` y buscá la sección `var FILES = [`
4. Agregá una línea por cada archivo:
```
{ name: 'CTRL_TB_Julio2026.xlsx', desc: 'Ventas TV — Julio 2026', date: '01/07/2026', url: 'archivos/CTRL_TB_Julio2026.xlsx' },
```

## Cómo cambiar la contraseña

1. Abrí `index.html`
2. Buscá la línea: `if(pwd === 'oncity2026')`
3. Reemplazá `oncity2026` por la nueva clave
4. Volvé a subir el archivo a GitHub

---

## Estructura de archivos

```
oncity-reportes/
├── index.html              ← Página principal con login y menú
├── tablero_cm.html         ← Tablero de Contribución Marginal
├── cuadro_tv_dia.html      ← Cuadro TV por día
├── cuadro_tv_acumulado.html ← Cuadro TV acumulado multi-día
├── archivos/               ← Carpeta para los Excel (crear en GitHub)
│   └── (acá van los .xlsx)
└── README.md               ← Este archivo
```

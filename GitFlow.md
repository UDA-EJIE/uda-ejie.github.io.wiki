# GitFlow de los repositorios UDA‑EJIE

## Índice

1. Ramas y convenciones de nombres
2. Flujo de trabajo
3. Versionado y tagging
4. Plantilla para liberaciones

## 1. Ramas y convenciones de nombres

### 1.1 Ramas principales

- `master` — rama estable.
- `develop-6.x` — desarrollo de las versiones 6.X.X.

### 1.2 Ramas secundarias

#### 1.2.1 Ramas de soporte
- `support-5.x` — soporte estable para las versiones 5.x.x.
- `support-4.x` — soporte estable para las versiones 4.x.x.
- `support-3.x` — soporte estable para las versiones 3.x.x.
- `support-2.x` — soporte estable para las versiones 2.x.x.

#### 1.2.2 Ramas de desarrollo
- `develop-5.x` — desarrollo de las versiones 5.X.X.
- `develop-4.x` — desarrollo de las versiones 4.X.X.
- `develop-3.x` — desarrollo de las versiones 3.X.X.
- `develop-2.x` — desarrollo de las versiones 2.X.X.

### 1.3 Ramas de implementación y corrección

- `feat-description` — ramas que parten de la rama `develop-Y.x` correspondiente a la versión en la que implementar los cambios.
- `fix-description` — similar a feature pero orientada a correctivos.

## 2. Flujo de trabajo

### 2.1 Creación y trabajo en ramas de implementación o corrección

1. Obtener ramas y seleccionar `develop-Y.x`:

```bash
git fetch origin
git checkout develop-Y.x
git pull origin develop-Y.x
```

2. Crear rama:

```bash
git checkout -b feat-description
```

3. Desarrollar con commits pequeños y ejecutando las pruebas de componentes de forma habitual mediante cualquiera de los siguientes comandos:

```bash
# Navegador completo
npm run test:karma
# Navegador headless
npm run test:karma:ci
```

4. Opcionalmente realizar un rebase periódico de `develop-Y.x` para minimizar conflictos:

```bash
git fetch origin
git rebase origin/develop-Y.x
```

5. Aplicar los cambios de la rama al repositorio remoto:

```bash
git push -u origin feat-description
```

### 2.2 Merge de rama

Abrir Pull Request o hacer push directamente hacia `develop-Y.x`:

#### 2.2.1 En caso de push directo

- Revisar el código y actualizar `develop-Y.x` con los cambios de la nueva rama:
```bash
git checkout develop-Y.x
git pull origin develop-Y.x
git merge --no-ff feat-description
git push origin develop-Y.x
```

Nota: el flag `--no-ff` crea un commit de merge, manteniendo el historial de la rama.

- Eliminar rama local y remota (opcional):
```bash
git branch -d feat-description
git push origin --delete feat-description
```

#### 2.2.2 En caso de Pull Request

Para simplificar el proceso de merge, crear el Pull Request desde la interfaz web del repositorio:

- Revisión de código (mínimo 1 verificador).
- Debe pasar CI (tests).  
- Recomendado usar squash en el merge para ayudar a mantener el historial limpio.

### 2.3 Preparar una release

Referirse al documento [Releases](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Releases) que explica detalladamente el proceso.


## 3. Versionado y tagging

- Usar **SemVer** (`MAJOR.MINOR.PATCH`).  
- Cada release en `master` o `support-Y.x` debe ser etiquetada con una versión: `vX.Y.Z`.  
- Actualizar `Actualizar-X.Y.Z.md` y `Versiones-X.Y.Z.md`.
- Adjuntar los distribuibles en la sección de `releases` de cada repositorio.


## 4. Plantilla para liberaciones

- [ ] Todas las features o fix planificados están mergeados en `develop-Y.x`.
- [ ] Ajustado el versionado. Comprobar también el documento `SECURITY.md` de cada repositorio porque determina las versiones soportadas.
- [ ] Las pruebas de componentes realizadas en `develop-Y.x` han pasado correctamente.
- [ ] Actualizar `Actualizar-X.Y.Z.md` y `Versiones-X.Y.Z.md`.
- [ ] Merge a `master` o `support-Y.x` y crear tag `vX.Y.Z`.
- [ ] Publicar artefactos (Nexus y GitHub).
- [ ] Replicar los tags en los repositorios de SVN.
- [ ] Desplegar aplicación de ejemplo (x21a) en el entorno de producción.

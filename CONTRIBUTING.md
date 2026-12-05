# Guía de contribución

## 1. Solicitar un Issue

Elige un Issue con la etiqueta `disponible`, comenta **SOLICITO TRABAJAR ESTE ISSUE** y espera la asignación de la auxiliar.

## 2. Fork, Clone y remotos

Crea un Fork desde GitHub y clónalo:

```bash
git clone https://github.com/TU-USUARIO/SIS2420-ACTIVIDAD-08.git
cd SIS2420-ACTIVIDAD-08
git remote -v
git remote add upstream https://github.com/ninoskacotah/SIS2420-ACTIVIDAD-08.git
git remote -v
```

`origin` debe apuntar a tu Fork y `upstream` al repositorio de la asignatura.

## 3. Sincronizar y crear una rama

```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
git switch -c issue-NUMERO-nombre-tarea
```

Convención: `issue-NUMERO-nombre-tarea`. Ejemplo: `issue-1-completar-suma`.

## 4. Realizar tres cambios y commits reales

Cada commit debe corresponder a una modificación real:

```bash
git add ruta/del/archivo.py
git commit -m "Completar operación de suma"
git commit -am "Mejorar mensaje del resultado"
git commit -am "Agregar segundo ejemplo de comprobación"
```

Adapta los mensajes a tu tarea y comprueba el archivo con `python ruta/del/archivo.py`.

## 5. Publicar y crear el Pull Request

```bash
git fetch upstream
git push -u origin issue-NUMERO-nombre-tarea
```

Abre un Pull Request hacia `ninoskacotah/SIS2420-ACTIVIDAD-08:main`, completa la plantilla e incluye `Closes #NUMERO`.

Si recibes observaciones, corrige en la misma rama, crea nuevos commits y vuelve a hacer Push. No abras otro Pull Request.

## Acciones reservadas a la auxiliar

La auxiliar asigna Issues, cambia etiquetas y estados del tablero, revisa contribuciones, solicita correcciones, aprueba y fusiona Pull Requests. Los estudiantes no deben cerrar Issues ni modificar `main` directamente.


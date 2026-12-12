# Bash, formatos de configuración y Make

## La idea de fondo

Todo lo que hacés a mano en la terminal se puede escribir en un archivo y ejecutar igual cada vez. Pero una máquina no "se da cuenta" cuando algo sale mal: hay que enseñarle a **avisar cuando falla**, a **no romper nada si se corre dos veces** y a **leer su configuración de algún lado**. Todo lo que sigue sale de esas tres necesidades.

---

## 1. Un script es una lista de comandos

```bash
#!/usr/bin/env bash
echo "Hola"
```

- La primera línea (`#!`) le dice al sistema qué intérprete usar.
- Se da permiso y se ejecuta: `chmod +x script.sh && ./script.sh`

## 2. Variables: nombrar un valor para reutilizarlo

```bash
nombre="Rodrigo"          # sin espacios alrededor del =
echo "Hola $nombre"
fecha=$(date +%F)         # guarda la salida de un comando
umbral="${1:-80}"         # primer argumento, o 80 si no se pasó
```

Siempre entre comillas (`"$var"`): si el valor tiene espacios, sin comillas Bash lo parte en varias palabras y todo se rompe.

## 3. Condicionales: decidir según un resultado

```bash
if [[ -f /etc/passwd ]]; then
  echo "existe"
elif [[ -d /etc ]]; then
  echo "es carpeta"
else
  echo "no existe"
fi

if (( uso >= 80 )); then echo "alto"; fi   # comparación numérica
```

Tests útiles: `-f` archivo, `-d` carpeta, `-n` texto no vacío, `-z` texto vacío.
Un `if` en realidad evalúa el **código de salida** de un comando (ver punto 6).

## 4. Bucles: repetir sobre una lista

```bash
for archivo in *.log; do
  echo "Procesando $archivo"
done

while read -r linea; do
  echo "$linea"
done < entrada.txt
```

`for` recorre elementos conocidos; `while read` recorre líneas de un archivo o de la salida de otro comando.

## 5. Funciones: darle nombre a un bloque

```bash
log() {
  echo "$(date '+%F %T') $*"
}

log "Inicio"
```

`$1`, `$2`... son los argumentos de la función; `$*` son todos juntos. Evitan repetir código y concentran los cambios en un solo lugar.

## 6. Códigos de salida: cómo un comando dice "salió bien o mal"

Todo comando devuelve un número al terminar:

- `0` = éxito
- cualquier otro = error

```bash
ls /carpeta-que-no-existe
echo $?          # muestra el código del último comando

exit 1           # tu script también termina con un código
```

Así se comunican los programas entre sí: `if`, `&&`, `||`, Make y cualquier sistema de monitoreo solo miran ese número.

## 7. `set -euo pipefail`: que el script no siga si algo falló

Por defecto Bash **sigue ejecutando** aunque un comando falle. Eso es peligroso: un `cd` que falla y después un `rm -rf *` en la carpeta equivocada.

```bash
set -euo pipefail
```

| Opción | Qué evita |
|---|---|
| `-e` | Seguir después de un comando que falló |
| `-u` | Usar una variable que no existe (por ejemplo, por un error de tipeo) |
| `-o pipefail` | Que un error en medio de una tubería (`a \| b \| c`) pase desapercibido |

Va siempre en la segunda línea de todo script serio.

## 8. Scripts idempotentes: correrlos 1 o 100 veces da lo mismo

Un script puede ejecutarse dos veces por error, por un reintento o por un cron. Si no es idempotente, duplica, rompe o falla. La regla es describir **el estado final deseado**, no la acción.

```bash
mkdir -p /opt/app/logs                  # no falla si ya existe
ln -sfn /opt/app/v2 /opt/app/actual     # reemplaza el enlace
grep -qxF "export APP=1" ~/.bashrc || echo "export APP=1" >> ~/.bashrc   # agrega solo si falta
```

Pregunta de control: "¿qué pasa si lo corro otra vez?". Si la respuesta es "se rompe", falta una verificación.

## 9. Procesamiento de logs: filtrar, extraer, contar

Un log es texto línea por línea, y Bash encadena herramientas pequeñas con `|`, donde la salida de una es la entrada de la siguiente:

```bash
# los 5 mensajes de error más frecuentes
grep "ERROR" app.log | awk '{print $5}' | sort | uniq -c | sort -rn | head -5
```

- `grep` filtra líneas
- `awk` extrae columnas
- `sort` + `uniq -c` agrupan y cuentan
- `head` se queda con los primeros

---

## 10. Formatos de configuración: el mismo dato, distinta escritura

Un script no debería tener valores fijos adentro. Se separa **qué hace** (código) de **con qué valores lo hace** (configuración). Estos son los cuatro formatos habituales, mostrando lo mismo:

**INI**: simple, secciones y `clave=valor`. Sin tipos ni listas.
```ini
[servidor]
host=localhost
puerto=5432
```

**JSON**: estricto, ideal para que se comuniquen programas. No admite comentarios.
```json
{ "servidor": { "host": "localhost", "puerto": 5432 } }
```

**YAML**: legible para humanos, se estructura por indentación (los espacios importan, nunca tabs). Muy usado en Docker Compose, Kubernetes y CI/CD.
```yaml
servidor:
  host: localhost
  puerto: 5432
```

**TOML**: como INI, pero con tipos claros y anidado. Usado en `pyproject.toml` y Cargo.
```toml
[servidor]
host = "localhost"
puerto = 5432
```

| Formato | Comentarios | Tipos | Cuándo |
|---|---|---|---|
| INI | Sí | No | Configs simples |
| JSON | No | Sí | APIs, intercambio entre programas |
| YAML | Sí | Sí | Infraestructura, pipelines |
| TOML | Sí | Sí | Configs de proyecto |

Desde Bash, JSON se lee con `jq`: `jq -r '.servidor.host' config.json`.

---

## 11. Make: ejecutar tareas y solo lo necesario

Cuando un proyecto tiene varios comandos recurrentes (revisar, probar, levantar), nadie recuerda todos. Make los guarda con nombre en un `Makefile`.

```make
objetivo: dependencias
	comando        # esta línea empieza con TAB, no con espacios
```

- **Objetivo (target)**: el nombre de la tarea (`make audit`).
- **Dependencias**: lo que debe estar listo antes.
- **`.PHONY`**: avisa que el objetivo es una tarea y no un archivo.
- **`?=`**: define una variable con valor por defecto, que se puede cambiar con `make audit UMBRAL=90`.
- Si un comando falla (código ≠ 0), Make se detiene. Por eso encaja tan bien con scripts que usan códigos de salida.

---

## Práctica 1: script que audita el uso de disco y envía alertas

`scripts/auditar_disco.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

UMBRAL="${1:-80}"                         # porcentaje máximo permitido
DESTINO="${ALERTA_MAIL:-}"                # mail opcional, por variable de entorno
LOG="${LOG:-$HOME/auditoria-disco.log}"

log() { echo "$(date '+%F %T') $*" | tee -a "$LOG"; }

alertas=()

# df lista uso y punto de montaje; tail quita el encabezado
while read -r uso punto; do
  uso="${uso%\%}"                         # "85%" -> "85"
  if (( uso >= UMBRAL )); then
    alertas+=("$punto al ${uso}%")
  fi
done < <(df --output=pcent,target -x tmpfs -x devtmpfs -x squashfs | tail -n +2)

if (( ${#alertas[@]} > 0 )); then
  mensaje="Discos sobre ${UMBRAL}%: ${alertas[*]}"
  log "ALERTA: $mensaje"
  if [[ -n "$DESTINO" ]]; then
    echo "$mensaje" | mail -s "Alerta de disco" "$DESTINO"
  fi
  exit 1                                  # el código de salida avisa a quien lo llame
fi

log "OK: todos los discos bajo ${UMBRAL}%"
```

Qué aplica de lo visto: variables con valor por defecto, función `log`, bucle sobre la salida de `df`, condicional numérico, `set -euo pipefail`, código de salida `1` si hay alerta, y es idempotente (no modifica nada, solo lee y registra). Para correrlo cada hora: `0 * * * * /ruta/scripts/auditar_disco.sh 85`.

## Práctica 2: Makefile del laboratorio

```make
.PHONY: help lint audit clean
SHELL := /bin/bash
UMBRAL ?= 80

help:                ## Muestra las tareas disponibles
	@grep -E '^[a-z_-]+:.*##' $(MAKEFILE_LIST) | awk -F':.*## ' '{printf "%-8s %s\n", $$1, $$2}'

lint:                ## Revisa la sintaxis de los scripts
	bash -n scripts/auditar_disco.sh
	shellcheck scripts/*.sh

audit: lint          ## Revisa y ejecuta la auditoría de disco
	./scripts/auditar_disco.sh $(UMBRAL)

clean:               ## Borra los logs generados
	rm -f $(HOME)/auditoria-disco.log
```

Uso:

```bash
make help
make audit
make audit UMBRAL=90
```

`audit` depende de `lint`: si la sintaxis está mal, Make se detiene antes de ejecutar nada.

---

## Resumen en una línea por tema

- **Variables**: dar nombre a valores. **Condicionales/bucles**: decidir y repetir.
- **Funciones**: no repetir código.
- **Códigos de salida**: cómo los programas se avisan si salió bien o mal.
- **`set -euo pipefail`**: frenar ante el primer error.
- **Idempotencia**: poder correrlo varias veces sin consecuencias.
- **Logs**: filtrar y contar con tuberías.
- **INI/JSON/YAML/TOML**: separar la configuración del código.
- **Make**: darle nombre a las tareas y encadenarlas.

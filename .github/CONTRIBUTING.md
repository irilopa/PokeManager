# Guía de contribución

Gracias por tu interés en mejorar PokéManager. Esta guía explica cómo preparar el entorno, proponer cambios y enviar una contribución útil.

## Antes de empezar

- Consulta los [issues abiertos](https://github.com/irilopa/PokeManager/issues) para evitar trabajo duplicado.
- Usa una [plantilla de issue](https://github.com/irilopa/PokeManager/issues/new/choose) para informar de un error o proponer una mejora.
- Lee el [código de conducta](CODE_OF_CONDUCT.md).
- No incluyas contraseñas, claves, archivos de firma, datos personales ni secretos de Firebase en issues, commits o capturas.

## Configuración local

1. Haz un fork del repositorio y clónalo.
2. Crea una rama desde `main`:

   ```bash
   git switch main
   git pull
   git switch -c feature/nombre-descriptivo
   ```

3. Instala Android Studio con JDK 17 y Android SDK 36.
4. Registra una aplicación Android con el identificador `org.ivan.pokmanager` en tu propio proyecto de Firebase y coloca tu `google-services.json` en `app/`.
5. Habilita Authentication por correo y contraseña y Cloud Firestore. Consulta la [guía de instalación](../README.md#puesta-en-marcha) para configurar y desplegar las reglas.
6. Comprueba que el proyecto compila:

   ```bash
   ./gradlew assembleDebug
   ```

## Desarrollo

- Mantén los cambios pequeños, enfocados y relacionados con un único objetivo.
- Sigue la separación existente entre `presentation`, `domain` y `data`.
- Escribe o actualiza pruebas cuando cambie el comportamiento.
- Usa nombres claros y mensajes de usuario coherentes con el idioma de la aplicación.
- No cambies archivos generados ni añadas credenciales al repositorio.

Valida los cambios con:

```bash
./gradlew testDebugUnitTest
```

Para cambios relacionados con Authentication, Firestore o sus reglas:

```bash
firebase emulators:exec --only auth,firestore --project pokemanager-6113d \
  "./gradlew testDebugUnitTest"
```

## Documentación

`README.md` es la fuente en español. Si lo modificas, no edites `README.en.md` en el mismo cambio: el workflow **README translate** propone la traducción después de la fusión en `main`.

Actualiza también la documentación relacionada cuando cambie la instalación, la arquitectura, la configuración de Firebase o las contribuciones.

## Pull requests

1. Actualiza tu rama con `main` y resuelve cualquier conflicto.
2. Ejecuta las comprobaciones aplicables y añade capturas si cambia la interfaz.
3. Crea un pull request con un título conciso y completa la [plantilla](pull_request_template.md).
4. Vincula el issue relacionado y describe cómo se ha probado el cambio.
5. Responde a los comentarios de revisión y evita añadir cambios no relacionados.

Las comprobaciones automatizadas deben estar en verde antes de la fusión. Si una prueba no se puede ejecutar, explica el motivo en el pull request.

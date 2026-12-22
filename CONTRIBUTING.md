# Cómo contribuir

1. Crea una rama desde `main`.
2. Instala las dependencias con `pip install -r requirements-dev.txt`.
3. Antes de abrir el PR, verifica que todo pase:

   ```bash
   ruff check . && ruff format --check .
   mypy
   pytest
   ```

4. Conserva la atribución de `NOTICE` y la licencia Apache 2.0.

Los mensajes de commit van en español y siguen el estilo `tipo(alcance): descripción`
(`feat`, `fix`, `docs`, `test`, `refactor`, `ci`, `chore`).

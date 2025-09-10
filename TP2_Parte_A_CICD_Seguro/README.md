# TP2 – Parte A: CI/CD Seguro con GitHub Actions y Gestión de Claves Privadas

Este repositorio es un **esqueleto** para cumplir con el Trabajo Práctico. Incluye:
- Pipelines de CI/CD seguros en GitHub Actions.
- Escaneo de secretos, dependencias y contenedores.
- Ejemplo de *key management* y rotación.
- App mínima en Python + tests para demostrar el flujo.

## Estructura
```
.
├─ app/                # App mínima de ejemplo
├─ tests/              # Tests con pytest
├─ docs/               # Riesgos, evidencias
├─ policy/             # Políticas (gestión de claves)
├─ .github/workflows/  # Workflows de Actions
└─ .github/            # CODEOWNERS, dependabot, SECURITY.md
```

## Requisitos previos
- Habilitar **Branch Protection** en `main`: 1+ code review, status checks obligatorios, no-push directo.
- Configurar **Environments**: `staging` y `production` con *required reviewers*.
- Cargar **Secrets** en el nivel adecuado (Org/Repo/Environment): ver `policy/key-management.md`.
- Activar **Code Scanning** si se usa CodeQL (desde *Security > Code security and analysis*).

## Comandos locales (opcional)
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

## Evidencias a subir al informe (sugeridas)
- Capturas de: branch protection, environments, secrets, ejecuciones de workflows, bloqueos por PR, aprobación manual a producción, resultados de escaneos.
- Enlaces a *runs* exitosos/fallidos con explicación breve.
```


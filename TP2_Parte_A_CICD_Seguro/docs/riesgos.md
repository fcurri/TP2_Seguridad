# Registro de Riesgos (extracto)

| ID | Riesgo                                    | Prob. | Impacto | Mitigación |
|----|-------------------------------------------|:-----:|:-------:|------------|
| R1 | Fuga de secretos al repo                  |  M    |   A     | Gitleaks, revisiones, educación, branch protection |
| R2 | Dependencia vulnerable                    |  M    |   M     | Dependabot, Trivy, CodeQL, actualizaciones |
| R3 | Acción de terceros comprometida           |  B    |   A     | Pin por SHA, revisión de mantenedores |
| R4 | Despliegue no autorizado a producción     |  B    |   A     | Environments con reviewers, reglas de PR |
| R5 | Runner comprometido                       |  B    |   A     | Permisos mínimos, OIDC, secrets sólo por environment |
| R6 | Imagen Docker con CVEs críticos           |  M    |   A     | Trivy bloquea, políticas de no-release con CVEs altas |

Leyenda: B=Baja, M=Media, A=Alta.

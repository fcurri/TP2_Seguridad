# Política de Gestión de Claves (Key Management)

## Inventario
- **Tipos**: SSH (desarrollo), tokens de registro (CI/CD), claves API externas.
- **Ubicación**: GitHub Secrets (Org/Repo/Environment) o proveedores con **OIDC** (preferido).
- **Propietario**: Responsable de cada sistema (RACI).

## Generación segura
- Generar claves en equipos confiables (o HSM/KMS).
- Preferir claves **ed25519** (SSH) y longitud >= 2048 (RSA) si aplica.
- Registrar huellas y fecha de creación.

## Almacenamiento
- Nunca commitear llaves privadas.
- Usar `secrets` a nivel de **Environment** para separar `staging`/`production`.
- Aplicar principio de **menor privilegio** y rotación automática cuando sea posible.

## Rotación
- Periódica (<= 90 días) y por evento (incidentes, salida de personal).
- Llevar registro en `docs/riesgos.md` (tabla de rotaciones).

## Uso en CI/CD
- **Preferir OIDC** para acceso temporal a nubes/registries.
- Pin de acciones por **SHA**.
- `permissions:` mínimas en workflows.
- Revisores obligatorios para desplegar a `production`.

## Retiro
- Revocar y borrar secret, invalidar tokens, actualizar inventario.


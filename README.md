# SIMA-U — Repositorio de Control de Configuración y Requisitos (UPHN)

Repositorio oficial de ingeniería de requisitos del **Sistema de Matrículas Universitarias (SIMA-U)** de la Universidad Privada Horizonte del Norte (UPHN) — Resultado de Aprendizaje N.° 4 (RA4), alineado íntegramente con el **Documento Final de Requisitos v4.0** (Tablas 47–50 y Figura 5).

Este repositorio ya incluye la carpeta `.git/` inicializada con el historial completo de commits, merges, **8 ramas** y **5 etiquetas anotadas**.

## Estructura de Elementos bajo Control de Configuración (CI-01 a CI-06)

| Código CI | Elemento de configuración | Ubicación |
| :--- | :--- | :--- |
| **CI-01** | Documento Final de Requisitos v4.0 y líneas base históricas (`v2.0` RA3, `v3.0` Cap. 1) | `docs/requisitos/` |
| **CI-02** | Modelos Arquitectónicos, UML 2.5.1 y BPMN 2.0 (14 Anexo A + 5 figuras principales) | `docs/modelos/` |
| **CI-03** | Matriz de trazabilidad bidireccional (CSV y exportación ReqIF) | `docs/trazabilidad/` |
| **CI-04** | Actas de inspección/validación (`ACTA-INS-01`, `ACTA-VAL-02`) y 34 casos de prueba | `docs/validacion/` |
| **CI-05** | Solicitudes de cambio (`SC-01`–`SC-04`) y bitácora de auditoría (`AUD-01`–`AUD-04`) | `docs/cambios/` |
| **CI-06** | Contrato técnico OpenAPI 3.0.3 de pasarela de pagos | `docs/apis/SIMA-U_API_Pagos_v1.0.yaml` |

## Ramas (8) y Etiquetas Anotadas (5)

**Ramas:**
- `main`: Líneas base aprobadas y etiquetadas (`baseline-v1.0`, `baseline-v2.0`, `baseline-v3.0`, `baseline-v4.0`).
- `develop`: Integración continua (incluye la versión revisada `v3.1`).
- `change/SC-01`: Recuperación de contraseña para cuentas institucionales (`<= 30 min`).
- `change/SC-02`: Selección provisional sin descuento y reserva atómica de vacantes.
- `change/SC-03`: Independencia de validaciones, pago conciliado y mínimo de 12 créditos.
- `feature/validacion`: Actas formales y catálogo de 34 casos de prueba.
- `feature/trazabilidad`: Matriz bidireccional CSV e intercambio ReqIF.
- `feature/documentacion`: ERS Final v4.0 y figuras técnicas principales.

**Etiquetas:**
- `baseline-v1.0` *(18-10-2026)* — Consolidación inicial RA1/RA2.
- `baseline-v2.0` *(15-11-2026)* — Especificación RA3, modelos UML/BPMN y API OpenAPI 3.
- `baseline-v3.0` *(01-12-2026)* — Consolidación Cap. 1 (5 dominios, 46 subrequisitos).
- `v3.1` *(11-12-2026)* — Implementación aprobada de `SC-01`, `SC-02` y `SC-03`; acotamiento `SC-04`.
- `baseline-v4.0` *(16-12-2026)* — Línea base final aprobada RA4.

## Verificación local del historial

```bash
git status
git branch -a
git tag -n
git log --all --graph --oneline --decorate
```

## Publicación en GitHub (todas las ramas y etiquetas)

1. Crea un repositorio público **vacío** en GitHub llamado `SIMA-U-Requisitos-RA4` (sin README, sin `.gitignore` y sin licencia).
2. Abre una terminal dentro de esta carpeta y ejecuta:

```bash
git remote add origin https://github.com/TU_USUARIO/SIMA-U-Requisitos-RA4.git
git push -u origin main
git push -u origin --all
git push origin --tags
```

## Equipo de Desarrollo (Ciclo VI — 2026)

- Acosta Vásquez Cesar Fabricio *(Coordinador de validación y calidad)*
- Becerra Montejo Enzo Giovanny *(Especialista en trazabilidad)*
- Becerra Montenegro Alessandro *(Especialista en trazabilidad)*
- Huamán Reyes Santiago Benjamín *(Gestor de cambios y versiones)*
- Loayza Acosta Matthew Gonzalo *(Gestor de cambios y versiones)*
- Martínez Cruz Carlos Wilmer *(Integrador y documentador)*
- Wong Diaz Fernando Jacob *(Integrador y documentador)*

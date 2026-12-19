# BiCIAM — Laboratorio de Desarrollo y Herramientas (ULL)

[![CI Pipeline](https://github.com/alu0101679525/lab-dht-bicam-EduardoMarichal/actions/workflows/ci-pipeline.yml/badge.svg)](https://github.com/alu0101679525/lab-dht-bicam-EduardoMarichal/actions/workflows/ci-pipeline.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=alu0101679525_lab-dht-bicam-EduardoMarichal&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=alu0101679525_lab-dht-bicam-EduardoMarichal)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=alu0101679525_lab-dht-bicam-EduardoMarichal&metric=coverage)](https://sonarcloud.io/summary/new_code?id=alu0101679525_lab-dht-bicam-EduardoMarichal)
[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=alu0101679525_lab-dht-bicam-EduardoMarichal&metric=bugs)](https://sonarcloud.io/summary/new_code?id=alu0101679525_lab-dht-bicam-EduardoMarichal)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=alu0101679525_lab-dht-bicam-EduardoMarichal&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=alu0101679525_lab-dht-bicam-EduardoMarichal)
[![SonarQube Cloud](https://sonarcloud.io/images/project_badges/sonarcloud-light.svg)](https://sonarcloud.io/summary/new_code?id=alu0101679525_lab-dht-bicam-EduardoMarichal)

Proyecto **BiCIAM** desarrollado para las **Prácticas 5 y 6** de la asignatura *Laboratorio de Desarrollo y Herramientas* (Universidad de La Laguna).

---

## Integración Continua (Pipeline CI - GitHub Actions)

El pipeline de Integración Continua está definido en [`.github/workflows/ci-pipeline.yml`](.github/workflows/ci-pipeline.yml) y se ejecuta automáticamente en cada `push` a `main`/`master` y en cada `pull_request`.

Consta de **4 etapas encadenadas (Jobs)**:

1. **A. Build & Unit Test (`build-and-test`)**:
   - Compila el proyecto con Maven (JDK 17) y ejecuta las pruebas unitarias **JUnit 5** mediante `mvn -B clean verify`.
   - Si alguna prueba falla, el pipeline se detiene inmediatamente y se marca como fallido.
2. **B. Quality & Security Analysis (`quality-and-security`)**:
   - **JaCoCo**: Genera el informe de cobertura de código.
   - **PMD y Checkstyle**: Realiza el análisis estático de calidad y estilo.
   - **SpotBugs + FindSecBugs (SAST)**: Genera el informe completo y bloquea el pipeline si detecta vulnerabilidades de seguridad de **Criticidad Alta** (`spotbugs-security-include.xml`).
   - **OWASP Dependency-Check**: Audita dependencias frente a la base NVD y bloquea el pipeline si detecta CVEs de **Criticidad Alta o Crítica** (`CVSS >= 7.0`).
   - Publica los informes generados como artefacto (`quality-security-reports`).
3. **C. SonarCloud Scan (`sonarcloud-scan`)**:
   - Solo se ejecuta si las etapas **A** y **B** han finalizado con éxito.
   - Sube el análisis estático y el informe de cobertura JaCoCo a **SonarCloud**.
   - Verifica mediante `-Dsonar.qualitygate.wait=true` que el **Quality Gate** sea **Aprobado (Passed)**; en caso contrario, el pipeline falla.
4. **D. Package & Publish Artifact (`package-artifact`)**:
   - Solo se ejecuta si todas las etapas anteriores (A, B y C) son exitosas.
   - Empaqueta el JAR ejecutable (`target/biciam-1.0.0-SNAPSHOT.jar`) y lo publica como artefacto descargable (`biciam-jar`) en GitHub Actions.

---

## Evidencias de Ejecución del Pipeline de CI

Todas las ejecuciones del pipeline pueden consultarse en la pestaña [Actions del repositorio](https://github.com/alu0101679525/lab-dht-bicam-EduardoMarichal/actions/workflows/ci-pipeline.yml) y en el [informe de SonarCloud](https://sonarcloud.io/summary/new_code?id=alu0101679525_lab-dht-bicam-EduardoMarichal).

| Tipo de Ejecución | Run ID / Enlace | Commit | A. Build & Unit Test | B. Quality & Security | C. SonarCloud Scan | D. Package Artifact | Detalle |
|---|---|---|:---:|:---:|:---:|:---:|---|
| **Ejecución fallida** *(Quality Gate)* | [Run #50421072309](https://github.com/alu0101679525/lab-dht-bicam-EduardoMarichal/actions/runs/50421072309) | `156ad7d` | ✅ `success` | ✅ `success` | ❌ `failure` | ⏭️ `skipped` | Fallo intencionado/detectado en el **Quality Gate** de SonarCloud por cobertura insuficiente (`40.3% < 80%`) al no aplicarse exclusiones de cobertura sobre las clases no probadas; la etapa D se omitió correctamente. |
| **Ejecución exitosa** *(Todas en verde)* | [Run #50421977944](https://github.com/alu0101679525/lab-dht-bicam-EduardoMarichal/actions/runs/50421977944) | `0ecdf06` | ✅ `success` | ✅ `success` | ✅ `success` | ✅ `success` | **29/29** pruebas JUnit 5 superadas, **0** vulnerabilidades altas (SpotBugs/OWASP), **Quality Gate Aprobado** en SonarCloud (**91.2%** de cobertura, **0** Bugs, **0** Vulnerabilidades) y artefactos publicados (`biciam-jar` y `quality-security-reports`). |

---

## Comandos Principales

### Compilar y ejecutar pruebas unitarias
```bash
mvn clean verify
```

### Ejecutar análisis de calidad y seguridad localmente
```bash
mvn pmd:pmd checkstyle:checkstyle spotbugs:spotbugs
mvn spotbugs:check -Dspotbugs.failOnError=true -Dspotbugs.threshold=High -Dspotbugs.includeFilterFile=spotbugs-security-include.xml
mvn dependency-check:check
```

### Documentación (Doxygen)
La configuración se encuentra en [`Doxyfile`](Doxyfile) y la documentación HTML generada en `docs/html/index.html`.

### Ejecución en Contenedor Docker
```bash
# Linux / macOS
./docker-run.sh

# Windows (PowerShell)
.\docker-run.ps1

# Windows (CMD)
docker-run.bat
```

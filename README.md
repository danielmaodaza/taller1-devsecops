# 🛡️ Análisis DevSecOps — Preguntas Orientadoras

Consolidado de respuestas al taller de seguridad en entornos DevSecOps, abordando los principios fundamentales de identidad, criptografía, privilegios mínimos e higiene de repositorios.

---

## 📋 Contenido

| # | Tema | Concepto Clave |
|---|------|---------------|
| 1 | 🔍 Trazabilidad | `user.name` / `user.email` en Git |
| 2 | 🔐 Cifrado Asimétrico | Llaves SSH pública vs privada |
| 3 | ⚡ Mínimo Privilegio | Tokens de Acceso Personal (PAT) |
| 4 | 📁 Higiene del Repositorio | Archivo `.gitignore` |
| 5 | 🚨 Exposición de Secretos | API keys y contraseñas en el historial |

---

## 🔍 1. Trazabilidad — `user.name` y `user.email`

Dejar la identidad sin configurar o usar datos genéricos rompe el principio de **trazabilidad y no repudio**.

**Riesgos:**
- ❌ No se puede atribuir un commit a una persona real
- ❌ Auditorías e investigaciones forenses quedan incompletas
- ❌ Facilita el *spoofing* dentro del historial de commits
- ❌ Incumplimiento normativo: ISO 27001, SOC 2, PCI-DSS

> ⚠️ En DevSecOps, cada commit debe estar asociado a una identidad verificable para garantizar gobernanza, accountability e investigación forense.

---

## 🔐 2. Cifrado Asimétrico — Llaves SSH

SSH utiliza criptografía asimétrica compuesta por dos llaves complementarias:

| Llave | Función |
|-------|---------|
| 🔓 **Pública** | Se comparte con el servidor (GitHub). Actúa como el "candado". |
| 🔐 **Privada** | Reside solo en el equipo local. Firma los desafíos de autenticación. |

**Si un tercero obtiene la llave privada puede:**
- 🚨 Suplantar tu identidad en GitHub
- 🚨 Hacer push de código malicioso o introducir *backdoors*
- 🚨 Comprometer la cadena de suministro de software

> ⚡ **Respuesta inmediata:** revocar la llave en GitHub → generar un nuevo par → analizar accesos sospechosos.

---

## ⚡ 3. Principio de Mínimo Privilegio — PAT

Asignar permisos de **Administrador** a un PAT viola el principio POLP (*Principle of Least Privilege*) y amplía el *blast radius* ante cualquier incidente.

**Riesgos de un PAT con Full Control:**
- ❌ Eliminación completa de repositorios (irreversible)
- ❌ Modificación de políticas de ramas protegidas
- ❌ Compromiso total de la organización si el token se filtra en logs de CI/CD

**✅ Buenas prácticas:**
- Usar *Fine-grained tokens* con permisos `Read/Write` únicamente
- Definir fecha de expiración
- Rotar periódicamente y auditar tokens activos

---

## 📁 4. Higiene del Repositorio — `.gitignore`

El archivo `.gitignore` actúa como **control preventivo** para evitar la exposición de secretos.

**Archivos que NUNCA deben subirse:**

| Categoría | Ejemplos |
|-----------|---------|
| 🔑 Llaves & Certificados | `id_rsa`, `id_ed25519`, `*.pem`, `*.key` |
| ⚙️ Variables de Entorno | `.env`, `config.json`, `secrets.yml` |
| 📦 Dependencias | `node_modules/`, binarios compilados, `*.exe` |
| 📋 Logs Sensibles | `*.log`, dumps de bases de datos |

---

## 🚨 5. Exposición de Secretos

> ❌ **NO.** Borrar un archivo y hacer un nuevo commit **no elimina el secreto del historial de Git.**

Git mantiene un historial completo de objetos. El secreto sigue accesible en commits anteriores y puede ser extraído con herramientas como **TruffleHog** o **GitLeaks**.

**✅ Respuesta correcta:**

```bash
# 1. Revocar inmediatamente la credencial comprometida (PRIORITARIO)

# 2. Limpiar el historial del repositorio
git filter-repo --path archivo-con-secreto --invert-paths

# 3. Forzar push del historial reescrito
git push origin --force --all

# 4. Notificar al equipo de seguridad y generar nueva credencial
```

> 🔑 **Regla DevSecOps:** *secreto expuesto = secreto comprometido.* La revocación es siempre prioritaria.

---

## 🏁 Conclusiones

| | Conclusión |
|-|-----------|
| 🔍 | La identidad verificable en cada commit es el primer eslabón de la cadena de responsabilidad y auditoría. |
| 🔐 | El cifrado asimétrico SSH es robusto solo si la llave privada se protege con rigurosidad absoluta. |
| ⚡ | El mínimo privilegio no es opcional — reduce exponencialmente el impacto de cualquier incidente. |
| 📁 | Prevenir es más eficiente que remediar: el `.gitignore` debe configurarse desde el inicio del proyecto. |
| 🚨 | Git no olvida por diseño. Revocar, limpiar y notificar son los tres pasos ante cualquier exposición. |

---

> ✅ **Aplicar gobernanza de identidad, autenticación fuerte, mínimo privilegio y protección activa de secretos no son opcionales en DevSecOps — son el estándar mínimo de profesionalismo.**

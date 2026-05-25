# UX Accessibility Auditor

Agente de auditoría UX y accesibilidad construido con OpenAI Agents SDK.

## Funciones

- Auditorías WCAG
- Revisión UX
- Detección de problemas de accesibilidad
- Revisión de formularios
- Jerarquía visual
- UX writing
- Recomendaciones accionables
- Priorización de problemas

---

## Instalación

Clona el repositorio:

```bash
git clone https://github.com/TU_USUARIO/ux-accessibility-auditor.git
```

Entra en la carpeta:

```bash
cd ux-accessibility-auditor
```

Crea entorno virtual:

```bash
python3 -m venv .venv
```

Activa el entorno:

```bash
source .venv/bin/activate
```

Instala dependencias:

```bash
pip install -r requirements.txt
```

---

## Configuración

Crea un archivo `.env` usando `.env.example`

```bash
cp .env.example .env
```

Después añade tu API key:

```env
OPENAI_API_KEY=tu_api_key
```

---

## Ejecutar

```bash
python3 main.py
```

---

## Ejemplo de uso

```text
Analiza este botón:
<button>Haz click</button>
```

---

## Stack

- Python
- OpenAI Agents SDK
- dotenv
- GitHub

---

## Autor

Leyre Carrascosa
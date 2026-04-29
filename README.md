# Mi Colección de Agentes OpenCode

Este repositorio contiene agentes personalizados para OpenCode, diseñados para tareas específicas de desarrollo.

## Agentes Disponibles

### code-auditor
Agente auditor de código con máxima precisión. Encuentra errores, bugs y vulnerabilidades con margen de error mínimo.

**Características:**
- Análisis paso a paso de lógica de código
- Detección de errores de sintaxis y lógica
- Identificación de vulnerabilidades de seguridad
- Verificación de manejo de errores
- Reporte detallado con evidencia directa

**Uso:**
```
@code-auditor [consulta sobre código]
```

**Configuración:**
- Modelo: `anthropic/claude-sonnet-4-5`
- Temperatura: 0.1 (máxima precisión)
- Permisos: Solo lectura (deny para edit, write, bash)

## Instalación

1. Clona este repositorio:
```bash
git clone https://github.com/TU_USUARIO/mi-opencode-agentes.git
```

2. Copia los agentes a tu configuración de OpenCode:
```bash
cp -r .opencode/agents/* ~/.config/opencode/agents/
```

## Contribuciones

Si quieres agregar más agentes, siéntete libre de hacer un fork y Pull Request.

## Licencia

MIT

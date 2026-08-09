---
name: continuous-learning
description: "[OBSOLETO - usar continuous-learning-v2] Extractor v1 basado en hook Stop. No invocar ni instalar para aprendizaje continuo, aprendizaje de sesión o extracción de patrones. Dirigir esas solicitudes a continuous-learning-v2."
origin: ECC
---

# Aprendizaje Continuo v1, archivado

> **Obsoleto desde 2026-04-28.** Usa `continuous-learning-v2`.
>
> v2 reemplaza este diseño: observa con hooks `PreToolUse` y `PostToolUse`, aprende instintos atómicos con confianza y permite alcance por proyecto con promoción global.
>
> Este archivo existe solo para referencia histórica y compatibilidad con instalaciones antiguas. No actives, modifiques ni recomiendes v1 para instalaciones nuevas.

## Redirección obligatoria

Para cualquiera de estas solicitudes, usa `continuous-learning-v2`:

- Aprendizaje continuo o por sesión.
- Extracción automática o manual de patrones.
- Configuración de hooks de observación.
- Revisión, curación o promoción de conocimiento aprendido.
- Comparación de alternativas modernas de aprendizaje.

Ejemplo:

```text
Usuario: "Configura aprendizaje continuo para este proyecto."
Acción: usar continuous-learning-v2; no añadir un hook Stop de v1.
```

## Referencia histórica de v1

v1 evaluaba una sesión al finalizar mediante un hook `Stop` e intentaba convertir patrones reutilizables en skills bajo:

```text
~/.claude/skills/learned/
```

Flujo histórico:

1. Comprobar que la sesión superara `min_session_length`.
2. Buscar patrones como resoluciones de errores, correcciones del usuario y técnicas de depuración.
3. Filtrar patrones triviales, irrepetibles o externos.
4. Generar un skill aprendido, normalmente sujeto a aprobación manual.

Limitaciones importantes:

- Un hook `Stop` solo observa al terminar y no captura decisiones de herramientas de forma estructurada.
- La disponibilidad de una transcripción completa depende del entorno del hook; no debe asumirse sin validarla.
- La extracción al final de sesión puede perder contexto o mezclar patrones no relacionados.
- Guardar todo globalmente favorece la contaminación entre proyectos.
- Un patrón no debe convertirse en skill solo por aparecer una vez.

## Configuración histórica

Ejemplo de `config.json` usado por instalaciones v1:

```json
{
  "min_session_length": 10,
  "extraction_threshold": "medium",
  "auto_approve": false,
  "learned_skills_path": "~/.claude/skills/learned/",
  "patterns_to_detect": [
    "error_resolution",
    "user_corrections",
    "workarounds",
    "debugging_techniques",
    "project_specific"
  ],
  "ignore_patterns": [
    "simple_typos",
    "one_time_fixes",
    "external_api_issues"
  ]
}
```

Interpretación de campos:

| Campo | Regla histórica |
|---|---|
| `min_session_length` | No evaluar sesiones con menos mensajes que este valor. |
| `extraction_threshold` | Exigir evidencia suficiente antes de proponer un patrón. |
| `auto_approve` | Mantener en `false` salvo que exista revisión humana explícita. |
| `learned_skills_path` | Directorio de salida de los skills v1. Debe existir y ser escribible. |
| `patterns_to_detect` | Categorías permitidas para extracción. |
| `ignore_patterns` | Casos que no deben convertirse en aprendizaje reutilizable. |

## Hook histórico

Una instalación v1 podía añadir lo siguiente a `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/skills/continuous-learning/evaluate-session.sh"
          }
        ]
      }
    ]
  }
}
```

No copies esta configuración en instalaciones nuevas. Si existe por compatibilidad, verifica antes que el script exista, que pueda leer únicamente los datos previstos por el entorno y que no sobrescriba skills sin aprobación.

## Tipos de patrones históricos

| Patrón | Criterio mínimo |
|---|---|
| `error_resolution` | Error reproducible, causa identificada y solución verificable. |
| `user_corrections` | Preferencia repetida o instrucción explícita y durable del usuario. |
| `workarounds` | Limitación concreta de una dependencia con solución estable. |
| `debugging_techniques` | Método que produjo evidencia útil y puede repetirse. |
| `project_specific` | Convención confirmada del proyecto, no una decisión aislada. |

No extraer:

- Erratas o cambios cosméticos de una sola vez.
- Fallos de servicios externos sin solución local estable.
- Secretos, credenciales, datos personales o contenido sensible.
- Instrucciones que contradigan reglas del proyecto o del usuario.
- Patrones sin evidencia de reutilización.

## Comparación histórica con v2

| Aspecto | v1 archivado | v2 recomendado |
|---|---|---|
| Observación | Hook `Stop` al final de sesión | Hooks `PreToolUse` y `PostToolUse` |
| Unidad aprendida | Skill completo | Instinto atómico |
| Confianza | Sin puntuación explícita | Confianza ponderada |
| Alcance | Principalmente global | Proyecto con promoción global |
| Evolución | Patrón a skill directamente | Instinto, agrupación y promoción |
| Fiabilidad | Dependiente del cierre y contexto de sesión | Basada en eventos de herramientas |

Para la especificación vigente, consulta `docs/continuous-learning-v2-spec.md`.
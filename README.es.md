# Skill de aprendizaje activo para Muse

Cuando Muse se encuentra con un bloqueo, primero consulta su memoria; si no hay un método aplicable, busca según sea necesario. Explicará el motivo de la recomendación y sus limitaciones y, después de tu confirmación, lo probará. El método con el que quedes satisfecho se registrará en `memory/方法.md`. Cuando un mismo método se haya usado 5 veces y se haya mejorado 2 veces, Muse propondrá convertirlo en una skill independiente y esperará tu aprobación antes de hacerlo.

## Instalación

1. Copia toda la carpeta `skills/muse-active-learning/` al directorio de skills de Muse.
2. Añade el contenido de `skills/muse-active-learning/templates/AGENTS-snippet.md` al `AGENTS.md` global.
3. (Opcional) Si `memory/方法.md` aún no existe, copia `skills/muse-active-learning/templates/方法.md` a `memory/方法.md` como punto de partida de la biblioteca de métodos.

También puedes enviarle directamente el enlace de este repositorio a Muse y dejar que lo instale por sí mismo:

> Por favor instala esta skill: https://github.com/shuo4476-ship-it/muse-active-learning , y escribe las reglas de AGENTS-snippet.md en el AGENTS.md global

## Estructura de directorios

```
skills/muse-active-learning/
├── SKILL.md                 # la skill en sí
└── templates/
    ├── AGENTS-snippet.md    # reglas de enrutamiento obligatorias para añadir a AGENTS.md
    └── 方法.md               # plantilla de la biblioteca de métodos en memoria
```

## Grupo de intercambio MuseAi de 2000 personas

«Muse | AI黑科技分享» (Muse | Compartir tecnología IA avanzada): el número del grupo de QQ es **`603224798`**. Escanea el código con QQ o busca el número del grupo para unirte.

Al solicitar unirte al grupo, escribe **Github** en la nota de la solicitud.

<a href="assets/muse-ai-qq-group.jpg"><img src="assets/muse-ai-qq-group.jpg" alt="Código QR para unirse al grupo de QQ 603224798" width="280"></a>

## Agradecimientos

La idea proviene del artículo de [@HoneyBiu](https://x.com/HoneyBiu), «[让Muse学会主动性学习](https://x.com/HoneyBiu/status/2129199357215793307)» (Enseñar a Muse a aprender de forma activa); este repositorio lo ha organizado sobre esa base en una skill que se puede instalar directamente.

## Licencia

MIT

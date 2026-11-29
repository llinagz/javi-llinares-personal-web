---
name: "Arcade Vault"
slug: "arcade-vault"
description: "Salón recreativo web con clásicos arcade en Canvas 2D y rankings en vivo, construido mediante especificaciones y subagentes especializados."
longDescription: "Arcade Vault recupera el pulso directo de los recreativos clásicos en el navegador mientras sirve de banco de pruebas para diseñar software guiado por especificaciones y agentes con contexto acotado."
image: "../../assets/images/projects/arcade-vault.png"
perostatus: "En desarrollo"
techStack: ["Next.js", "TypeScript", "Canvas 2D", "Supabase", "Spec-Driven"]
featured: true
links:
  - label: "Repositorio"
    url: "https://github.com/llinagz/arcade-vault"
date: 2026-08-24
problem: "Al trabajar con asistentes de código es fácil caer en prototipos rápidos donde la arquitectura se diluye a medida que crecen las pantallas y las reglas de juego."
solution: "Construir una plataforma arcade modular en Next.js, Canvas 2D y Supabase donde cada motor, paleta visual o adaptación táctil nace antes como una especificación verificable."
currentStage: "MVP funcional con tres motores jugables (Asteroids, Tetris y Arkanoid), clasificaciones en Supabase, temas CRT y controles táctiles."
---

## Problema

Arcade Vault parte de una doble inquietud. En lo lúdico, recuperar la sencillez de los salones recreativos: abrir el navegador, jugar una partida corta y dejar tus iniciales en una tabla de clasificación compartida sin pasar por registros interminables. En lo técnico, poner a prueba cómo sostener el orden arquitectónico de un proyecto asistido por IA cuando deja de ser una maqueta de una tarde y empieza a sumar motores, persistencia y soporte móvil.

## Solución

La aplicación separa con claridad la plataforma —construida con Next.js, TypeScript y Supabase— de los juegos que aloja. Todo el flujo se apoya en *Spec-Driven Design*: antes de escribir código, cada entrega se redacta y revisa como una especificación acotada, apoyándose en subagentes con responsabilidades y memoria propias para planificar el catálogo, explorar mecánicas en pequeñas *game jams*, diseñar paletas de color o revisar la ergonomía táctil.

## Decisiones técnicas

Cada título jugable (*Asteroids*, *Tetris* y *Arkanoid*) vive encapsulado como una factoría independiente sobre Canvas 2D bajo un contrato mínimo de ciclo de vida y eventos. Ese aislamiento permite alternar entre tres paletas inspiradas en monitores de fósforo o montar un pad táctil que emite eventos de teclado sintéticos en móvil sin tocar la lógica interna de los motores. En el servidor, los rankings aplican políticas RLS en Supabase y degradan con elegancia si la base de datos no responde.

## Estado actual

El MVP reúne el catálogo navegable, el salón de la fama y tres clásicos jugables de principio a fin tanto en escritorio como en pantallas táctiles, con guardado anónimo de puntuaciones reales. El siguiente paso natural pasa por publicar una instancia estable, incorporar nuevos motores a partir de las especificaciones ya abiertas y completar la capa opcional de cuenta.

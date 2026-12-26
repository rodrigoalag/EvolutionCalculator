# Instrucciones para Claude

## REGLA CRITICA - NO PUSH AUTOMATICO
**NUNCA hacer git push sin que el usuario lo pida EXPLICITAMENTE.**
- NO asumir que hay que hacer push despues de un commit
- NO seguir patrones de sesiones anteriores
- SOLO hacer push cuando el usuario diga literalmente "push" o "hace push"
- Esperar instruccion explicita del usuario para cualquier operacion de git remoto

## REGLA CRITICA - BRANCHES
**NUNCA hacer merge o push a MAIN. SOLO a MAIN2.**
- La branch de produccion es main2, NO main
- Cuando el usuario pida merge a main, usar main2
- NUNCA tocar la branch main

# Amigo Secreto

Página estática (GitHub Pages) para sortear el amigo secreto en familia.

## Uso
1. El admin abre la página **sin nada después del `#`**.
2. Escribe los nombres (uno por línea), las parejas excluidas (opcional) y un mensaje (opcional).
3. Toca **Sortear** y manda a cada persona su link (botón Copiar o WhatsApp). La página no muestra el resultado.
4. Cada persona abre su link y toca **Ver mi amigo secreto**.

## Privacidad: modelo de confianza
- El resultado va **codificado** en el link (base64), no cifrado. Cualquiera que tenga un link puede decodificarlo.
- El repo no guarda nombres ni sorteos: todo ocurre en el navegador y queda solo en los links.
- Si se sortea de nuevo, los links anteriores siguen abriendo, pero muestran el sorteo viejo. Reparte solo los del último sorteo.

## Sorteo
Arma un solo ciclo con todos (A→B→C→…→A), así nadie se regala a sí mismo ni quedan parejas que se regalan mutuamente. Usa `crypto.getRandomValues`.

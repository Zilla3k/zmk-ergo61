# ergo61 (ZMK)

Teclado split ergonômico de 61 teclas: 2x nice!nano v2, trackball PMW3610 na metade direita
(central), ZMK Studio habilitado.

## Como usar
1. Crie um repositório vazio no GitHub e envie o conteúdo desta pasta (push).
   A aba **Actions** compila sozinha e gera os `.uf2` (artifact `firmware`).
2. Grave `settings_reset` nas duas metades (dois toques no reset, arraste o .uf2).
3. Grave `ergo61_left` na esquerda e `ergo61_right` na direita.
4. ZMK Studio: ligue a metade **direita** por USB, abra https://zmk.studio e,
   no teclado, segure `fn` (polegar T2 da esquerda) e toque `studio_unlock`
   (esquerda, linha R4, primeira tecla). Depois a edição é liberada.

## Trackball: ajustes
- Eixos trocados/invertidos: descomente `swap-xy`, `invert-x`, `invert-y` em `ergo61_right.overlay`.
- Sensibilidade: `cpi` (400 a 1000).
- Erro `Incorrect product id 0xFF` no log: mantenha `CONFIG_PMW3610_ALT_INIT_POWER_UP_EXTRA_DELAY_MS=1000`.

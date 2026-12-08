# CifraPalco Studio — v1.1

App web de cifras musicais, harmonia aplicada e performance ao vivo — violão, viola caipira (Cebolão em Mi) e ukulele. Transposição, capotraste, diagramas de acordes com som, editor "Cole & Cifre", OCR de PDF/foto, Raio-X Harmônico (graus I-IV-V), mapa de escala no braço, detector de tom por microfone e Roda P2P ao vivo (PeerJS).

Site: https://ederdandan.github.io/cifrando/

## Como rodar local

```bash
python3 -m http.server 8000
# abrir http://localhost:8000/
```

Abrir o `index.html` direto por `file://` funciona para o leitor, mas o Service Worker e o PWA exigem servidor local (ou GitHub Pages).

## O que foi melhorado na v1.1 (sobre o protótipo single-file)

1. **PWA (parcial):** `manifest.json`, `sw.js` (cache dos arquivos locais) e ícones 192/512, com registro do Service Worker no carregamento. Limite: as bibliotecas de estilo, fontes, ícones, PDF, OCR e P2P ainda vêm de CDN — sem internet elas não carregam, então não há offline total.
2. **Capo:** seletor de 0 a 12 (antes ia só até 9).
3. **Acessibilidade:** viewport com `maximum-scale=5` e zoom permitido (antes `maximum-scale=1.0, user-scalable=no`).
4. **Copiar cifra:** `navigator.clipboard.writeText` com fallback para `execCommand`.
5. **Wake Lock:** readquirido ao voltar de `visibilitychange` quando o auto-scroll está ativo.
6. **Banco de acordes ampliado:** viola (Cebolão E) +Am, Dm, G7, D7, Bm (pestana 7ª), F#7; ukulele +Dm, G7, D7, Bm; violão +Am7, Dm7, C7. Só foram adicionados shapes com digitação conferida nota a nota.
7. **Diagrama:** acorde sem shape cadastrado agora mostra "Shape não cadastrado" em vez de devolver o shape errado (antes caía no primeiro do banco, C).
8. **Áudio:** `playChordByName` respeita 7/maj7/m7/sus4/dim nos intervalos (antes só maior/menor).
9. **Roda P2P:** lê `#sala=XXXX` da URL e preenche o campo de seguidor; `roomCode` incluído no payload e payloads de outra sala são ignorados no BroadcastChannel; `instrument` também é sincronizado.
10. **Segurança/UX de dados:** `confirm()` antes de excluir música e antes de importar backup (que substitui todo o repertório).

## Não testado nesta versão

- PeerJS real entre dois aparelhos; Roda P2P testada só via split-screen local.
- OCR real de PDF/foto e microfone em aparelho físico.
- Instalação PWA em celular (só manifest/SW/servidor local conferidos).

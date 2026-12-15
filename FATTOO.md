# Fattoo Óculos

Versão da agência Fattoo do RayBan Claude (licença MIT; créditos e licença originais em `LICENSE` e `README.md`).
Liga os óculos Ray-Ban Meta Gen 2 e o iPhone a uma sessão do Claude Code num servidor Linux, acessível só pelo
Tailscale.

## O que mudou em relação ao original

| Mudança | Por quê |
|---|---|
| O servidor escuta só em `FATTOO_OCULOS_HOST` (IP do Tailscale); sem ele, só `127.0.0.1`. Nunca `0.0.0.0` | Não ficar aberto para qualquer rede |
| Painel com QR e token só em `127.0.0.1` (ver por `ssh -L 18790:localhost:18790`) | O token não aparece para a rede |
| Sem repasse de permissão para o celular (`claude/channel/permission` removido) | Uma frase com "ok" ou "manda" aprovava comando no servidor |
| No app, aprovação e confirmação só por **toque**; por voz, só "não" cancela | Voz de outra pessoa ou palavra mal entendida não aprova nada |
| Anexos para o celular só de dentro de `FATTOO_OCULOS_ANEXOS` (padrão `~/.claude/channels/raybanclaude/anexos`) | Texto lido pela câmera não consegue puxar arquivo do servidor |
| Pastas e fotos gravadas como privadas (700/600) | Outros usuários do servidor não leem |
| Hooks do projeto removidos (um baixava skills de uma conta do GitHub que não existe mais) | Nada roda sozinho na máquina |
| `bun install --frozen-lockfile` e SDK da Meta travado em 1.0.1 | Dependência não muda sem a gente ver |
| Removidos os workflows do instalador de Windows, das capturas de tela e o `vibeworks-check` | Só gerar o app do iPhone e testar o servidor |
| Português do Brasil como idioma padrão; "Ei Claude" / "Oi Claude" reconhecidos | Uso no Brasil |
| Sem reserva paga pela API (`directFallback` desligado) | Sem custo fora da assinatura |
| Nome no iPhone: **Fattoo Óculos**; bundle `br.com.fattoo.oculos` | Marca da agência |

## Próxima etapa (ainda não feita)

Ferramenta "pedir à agência": os óculos não executam nada; repassam o pedido do Fellipe ao Painel da agência, que faz
o que é seguro e pede toque num cartão para publicar, enviar a terceiros, apagar, gastar ou mexer no servidor.

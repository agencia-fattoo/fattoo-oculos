# Fattoo Óculos

Versão da agência Fattoo do RayBan Claude (licença MIT; créditos e licença originais em `LICENSE` e `README.md`).
Liga os óculos Ray-Ban Meta Gen 2 e o iPhone a uma sessão do Claude Code num servidor Linux, acessível só pelo
Tailscale.

## O que mudou em relação ao original

| Mudança | Por quê |
|---|---|
| O servidor escuta só em `FATTOO_OCULOS_HOST` (IP do Tailscale); sem ele, só `127.0.0.1`. `0.0.0.0`/`::` são recusados | Não ficar aberto para qualquer rede |
| Com `FATTOO_OCULOS_HOST` definido, o painel e o `/api/local` (que entregam o token) ficam inalcançáveis; o pareamento lê o arquivo do token | Nem a rede nem outras contas do servidor pegam o token |
| Sem repasse de permissão para o celular (`claude/channel/permission` removido) | Uma frase com "ok" ou "manda" aprovava comando no servidor |
| No app, aprovação e confirmação só por **toque**; por voz, só "não" cancela | Voz de outra pessoa ou palavra mal entendida não aprova nada |
| Anexos para o celular só de dentro de `FATTOO_OCULOS_ANEXOS` (padrão `~/oculos/anexos`, fora de `~/.claude`) | Texto lido pela câmera não consegue puxar arquivo do servidor |
| Pastas e fotos gravadas como privadas (700/600) | Outros usuários do servidor não leem |
| Hooks do projeto removidos (um baixava skills de uma conta do GitHub que não existe mais) | Nada roda sozinho na máquina |
| `bun install --frozen-lockfile` e SDK da Meta travado em 1.0.1 | Dependência não muda sem a gente ver |
| Removido o gateway alternativo `server/` (API paga, escutava em 0.0.0.0) e os workflows do instalador de Windows, das capturas de tela e o `vibeworks-check` | Só gerar o app do iPhone e testar o servidor |
| Português do Brasil como idioma padrão; ativação por **"E aí, Claudinho"** (também "E aí, Cláudio" e "Ei Claude") | Uso no Brasil |
| Sem reserva paga pela API (`directFallback` desligado) | Sem custo fora da assinatura |
| Nome no iPhone: **Fattoo Óculos**; bundle `br.com.fattoo.oculos` | Marca da agência |

## Próxima etapa (ainda não feita)

Ferramenta "pedir à agência": os óculos não executam nada; repassam o pedido do usuário a outro sistema, que só executa
ação de risco depois de um toque de confirmação.

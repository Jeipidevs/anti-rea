# Modo dono

Você, sua equipe e quem desenvolve o site precisam abrir o F12 sem cair na página sombra. Para isso
existe o **link de dono**.

## Como funciona

1. O assistente mostra o link no fim da instalação:
   `https://seusite.com.br/.anti-rea/dono/<código>`
2. Abra esse link uma vez em cada navegador que for usar.
3. O navegador ganha um passe de dono, que vale por um ano (ou até você limpar os cookies). Nesse
   tempo ele não passa pela verificação, a guarda não roda e o F12 fica livre.

Os [arquivos trancados](03-configurar.md#arquivos-trancados) continuam trancados também para o dono.
O F12 busca os mapas de código sozinho: com o passe de dono, esse pedido recebe um 404 simples, sem
registro e sem aviso.

## Acesso de desenvolvedor para muitos sites (operação do estúdio)

Quem opera vários porteiros pode abrir o link de dono de todos de uma vez sem ver o segredo: o
script `dono-dev.py` do `jpstudio-infra` (`scripts/anti-rea/`) calcula o código (mesma conta do
`codigoDeDono`) lendo o segredo da hospedagem dentro do próprio processo e abre o link no navegador.
É conveniência do estúdio, não faz parte do pacote do ANTI-REA.

## Cuidados

- Trate o link como senha. Não mande em grupo nem em texto aberto.
- Perdeu o link? Rode `npx @jeipidevs/anti-rea dono` na pasta da instalação e ele aparece de novo (no Docker,
  pela própria imagem: veja [Instalar](02-instalar.md#jeito-2-docker)).
- Quer trocar o link (alguém saiu da equipe)? Rode `npx @jeipidevs/anti-rea dono --novo` e reinicie o porteiro. O link antigo e os
  passes de dono antigos deixam de valer.
- No Docker, o `dono` roda fora do contêiner (com Node ou pela imagem, veja
  [Instalar](02-instalar.md#trocar-o-link-de-dono-no-docker)). Depois do `dono --novo`, rode
  `docker compose up -d`, que recria o contêiner. O `docker compose restart` não relê o `.env`, e o
  link antigo continuaria valendo.
- Tentativa com o link errado também vira aviso.

## De onde vem o código

O código do link sai de duas variáveis do `.env`:

- `ANTI_REA_SECRET`: o segredo que assina os passes. Trocar o segredo troca o link e derruba todos os
  passes, de dono e de visitante. Ele precisa ter pelo menos 32 caracteres: o assistente gera um de
  43, e à mão você gera um com `openssl rand -base64 32`. Com menos, o `start` recusa e diz isso. Sem
  ele, o porteiro sobe com um segredo que só vale até reiniciar.
- `ANTI_REA_OWNER_VERSION`: a versão do link de dono, um número inteiro a partir de 1 (sem a linha,
  vale 1). O `dono --novo` soma 1 nesse número. Muda só o link e os passes de dono; quem
  visita o site continua navegando. Se a linha aparecer mais de uma vez no `.env` (vale a última),
  o `--novo` deixa uma linha só, com a versão nova, e confere que é ela que vale antes de mostrar o
  link.

Se a variável também estiver no ambiente do processo (no painel da hospedagem, por exemplo), ela vale
mais que o `.env`: troque lá também.

# MU World Editor 3.0 (GamesWteam)

Versão corrigida e atualizada do **MU World Editor** (editor de mapas 3D para MU Online,
originalmente lançado em 2010 pela rpgsky.com) mantida pela equipe **GamesWteam**.

Este repositório é só uma referência pública do projeto — **as versões compiladas são
distribuídas por aqui mesmo, na seção Releases do GitHub**, não há mais nada publicado neste
repositório além deste README.

## O que é

O mesmo editor clássico de sempre — visual, atalhos e comportamento praticamente idênticos ao
original, sem redesign — empacotado num único arquivo (`WorldEditor.exe`), sem precisar instalar
nada, com um conjunto de correções em cima do binário original para:

- Abrir mapas de clients modernos (era "Trust Mu"/S21 e derivados), que usam formatos de
  criptografia que o editor original de 2010 não conhecia.
- Suportar modelos `.bmd` em versões mais novas (v14/v15), além das originais.
- Ler corretamente `.bmd`/texturas/atributos de terreno que vêm protegidos por uma camada extra de
  criptografia de terceiros usada por alguns clients.
- Corrigir uma série de travamentos do editor original (mapas com arquivo de objetos corrompido,
  pastas de objeto com letra maiúscula/minúscula diferente, modelos com hierarquia de ossos
  inválida, entre outros).
- Continuar 100% compatível com mapas e formatos antigos.

## Download

Veja a aba **[Releases](../../releases)** deste repositório para baixar a versão mais recente.

## Aviso sobre antivírus

Esse executável pode ser sinalizado por alguns antivírus heurísticos como suspeito. Isso é
esperado: as correções funcionam através de uma técnica de interceptação de chamadas do sistema
(comum em qualquer software que corrige um programa de terceiros sem ter o código-fonte original),
e esse tipo de comportamento tende a disparar detecções genéricas baseadas em heurística, não em
assinatura de vírus conhecida. Não há coleta de dados, conexão escondida ou qualquer malware
embutido.

## Créditos

- Editor original: **rpgsky.com** (2010)
- Correções, suporte a formatos novos e empacotamento: **GamesWteam** — www.gameswteam.com

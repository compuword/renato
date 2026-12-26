# Blue Rose Launcher

Atualizações do Blue Rose Launcher e do Blue Rose Client.

- `clients/`: os jars do Blue Rose Client de cada versão do Minecraft e o `index.json`
  (versão, novidades, sha1 e número do build de cada jar). Quando um jar muda, o launcher (1.7.0 ou
  mais novo) abre a tela de atualização, mostra as novidades e baixa só o que mudou, sem reinstalar.
  - `bluerose-ornithe-*` e `bluerose-fabric-*`: Fabric e Ornithe. `bluerose-client.jar`: 1.8.9 Clássico.
  - `bluerose-forge-*`: Forge e NeoForge (o mesmo jar serve para os dois). O launcher (1.8.0 ou mais novo) junta
    com o `bluerose-assets.zip`, que tem as imagens e fontes.
- Releases: o instalador do launcher, com o nome `Blue Rose Setup.exe`. Uma release com número maior
  que o da versão instalada (por exemplo `v1.7.1`) abre a tela de atualização do launcher.

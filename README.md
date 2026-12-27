# Huginn

App para Windows que ajuda no League of Legends: seleção de campeões, ARAM e ARAM: Caos (com as cartinhas), build durante a partida e coach de voz. Versão de teste, de uso pessoal.

Esta página guarda as atualizações do app. O Huginn confere aqui sozinho, ao abrir (no máximo a cada 6 horas) ou em **Ajustes → Procurar**, e se atualiza com um clique em **Atualizar agora**.

## Como funciona

A versão mais recente fica na pasta [`atualizacao`](atualizacao) com dois arquivos:

- `lol_pre_partida.py` — o app;
- `atual.json` — versão, tamanho, código de conferência (SHA-256) e novidades.

O app só instala o arquivo se ele vier inteiro e o código de conferência bater. A versão anterior fica guardada na pasta `backup`, e o histórico e as configurações não são apagados.

## Primeira instalação

Baixe o pacote completo na pasta [`instalar`](instalar) (`Huginn_X.Y.Z.zip`), extraia a pasta **Huginn** e abra **Abrir Huginn.bat**.

O Huginn não é afiliado à Riot Games. Ele só lê dados oficiais do cliente do LoL e não altera o jogo.

# Caso de uso:
## 1) Cadastros prévios (backend):
***
### Tabelas:
ORGANIZAÇÃO:
* ID-ORG, alfa, 8
* NOME-ORG, alfa, 50
* DESCRIÇÃO-ORG, texto, 1500
* LOGO-ORG, imagem
* DATA-CADASTRO-ORG, data

ÁREA-INTERESSE:
* ID-AI, alfa, 8
* NOME-AI, alfa, 30
* DESCRIÇÃO-AI, texto, 1000
* IMAGEM-AI, imagem

USUÁRIO:
* ID-USU, alfa, 8
* NOME-USU, alfa, 50
* EMAIL-USU, alfa, 100
* IMAGEM-USU, imagem
* SENHA-USU, alfa, 10

ÁREA-INTERESSE-ORGANIZAÇÃO:
* ID-AI, alfa, 8
* ID-ORG, alfa, 8

ÁREA-INTERESSE-USUÁRIO:
* ID-AI, alfa, 8
* ID-USU, alfa, 8

ATIVOS:
* ID-ATV, alfa, 8
* DESCRIÇÃO-ATV, texto, 1000
* LINK-ATV, alfa, 1000
* FLAG-DISPONÍVEL-ATV, binário
* DATA-ATV, data

ATIVO-USUÁRIO:
* ID-ATV-AU, alfa, 8
* ID-USU-AU, alfa, 8
* DATA-ENVIO-AU, data
* FLAG-DISPONÍVEL-AU, binário

ATIVO-ORGANIZAÇÃO:
* ID-ATV-AO, alfa, 8
* ID-ORG-AO, alfa, 8
* DATA-ENVIO-AO, data
* FLAG-DISPONÍVEL-AO, binário


Certo, preciso de uma App de push para play de vídeo linkado do YouTube, áudio em streaming de meu site e texto html. Com login e senha e controle de Bush por grupo de usuário e área de interesse.
# Caso de uso:
## 1) Cadastros prévios (backend):
### Sistema de manutenção das tabelas abaixo com devidas persistências e tratamento dos relacionamentos.
***
### Tabelas:
ORGANIZAÇÃO:
* ID-ORG, alfa, 8
* NOME-ORG, alfa, 50
* WHATSAPP-ORG, alfa, 16
* DESCRIÇÃO-ORG, texto, 1500
* LOGO-ORG, imagem
* DATA-CADASTRO-ORG, data
* PASSTHRU-ORG, alfa, 6

ÁREA-INTERESSE:
* ID-AI, alfa, 8
* NOME-AI, alfa, 30
* DESCRIÇÃO-AI, texto, 1000
* IMAGEM-AI, imagem

USUÁRIO:
* ID-USU, alfa, 8
* NOME-USU, alfa, 50
* EMAIL-USU, alfa, 100
* WHATSAPP-USU, alfa, 16
* IMAGEM-USU, imagem
* SENHA-USU, alfa, 10
* INTERVALO-USU, inteiro
* FLAG-EMAIL-USU-VÁLIDO, alfa, 1

ATIVOS:
* ID-ATV, alfa, 8
* ÁREA-INTERESSE_ID-AI, alfa, 8
* DESCRIÇÃO-ATV, texto, 1000
* LINK-ATV, alfa, 1000
* FLAG-DISPONÍVEL-ATV, binário
* DATA-HORA-ATV, data

ÁREA-INTERESSE-ORGANIZAÇÃO:
* ÁREA-INTERESSE_ID-AI, alfa, 8
* ORGANIZAÇÃO_ID-ORG, alfa, 8

ÁREA-INTERESSE-USUÁRIO:
* ÁREA-INTERESSE_ID-AI, alfa, 8
* ÁREA-INTERESSE_ID-USU, alfa, 8

ATIVO-ENVIADO-USUÁRIO:
* USUÁRIO_ID-USU, alfa, 8
* ATIVOS_ID-ATV, alfa, 8
* DATA-HORA-ENVIO-AU, data
* FLAG-DISPONÍVEL-AU, binário
* FEEDBACK-AU, inteito

ATIVO-ENVIADO-ORGANIZAÇÃO:
* ATIVOS_ID-ATV, alfa, 8
* ORGANIZAÇÃO_ID-ORG, alfa, 8
* DATA-HORA-ENVIO-AO, data
* FLAG-DISPONÍVEL-AO, binário

## 2) Uso (APP):
***
### 1o acesso:
* Baixa o APP e instala;
* Faz login com Facebook, Gmail ou Email;
* Informa se aceita receber mensagem por WhatsApp, CAPTURA NÚMERO DO WhatsApp;
* Define senha SENHA-USU;
* Informa PASSTHRU-ORG para vincular-se a uma organização;
* Informa INTERVALO-USU que deseja receber notificações push (em dias);

### Uso:
* Recebe push para acessar conteúdo enviado;
** Se Vídeo: Opção de Play imediato
** Se Audio: Opção de Play imediato
** Se HTML5: Abrir imediatamente
* Permitir feedback: 0 a 5 estrelas (barra deslizante) e registrar em FEEDBACK-AU;
* Manter organizado no APP os push por data permitindo filtro por ÁREA-INTERESSE-USUÁRIO // ÁREA-INTERESSE_ID-AI, alfa, 8;

# Em resumo:
***
* App de push para play de vídeo linkado do YouTube, áudio em streaming de meu site e texto html;
* Acesso por login e senha;
* Controle de push por organização e área de interesse.
---
Anexos: Modelo ER em PNG e arquivo de modelagem do MySQL Workbench.
# Caso de uso:
## 1) Cadastros prévios (backend):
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
* DATA-HORA-ATV, data

ATIVO-ENVIADO-USUÁRIO:
* ID-ATV-AU, alfa, 8
* ID-USU-AU, alfa, 8
* DATA-HORA-ENVIO-AU, data
* FLAG-DISPONÍVEL-AU, binário
* FEEDBACK-AU, inteito

ATIVO-ENVIADO-ORGANIZAÇÃO:
* ID-ATV-AO, alfa, 8
* ID-ORG-AO, alfa, 8
* DATA-HORA-ENVIO-AO, data
* FLAG-DISPONÍVEL-AO, binário

## 2) Uso (APP):
***
### 1o acesso:
* Baixa o APP e instala;
* Faz login com Facebook, Gmail ou Email;
* Informa se aceita receber mensagem por WhatsApp;
* Define senha SENHA-USU;
* Informa PASSTHRU-ORG para vincular-se a uma organização;
* Informa INTERVALO-USU que deseja receber notificações push (em dias);

### Uso:
* Recebe push para acessar conteúdo enviado;
** Se Vídeo: Play
** Se Audio: Play
** Se HTML5: Play
* Permitir feedback: 0 a 5 estrelas (barra deslizante) e registrar em ;
* Manter organizado no APP os push data permitindo filtro por ÁREA-INTERESSE-USUÁRIO // ID-AI, alfa, 8;


Certo, preciso de uma App de push para play de vídeo linkado do YouTube, áudio em streaming de meu site e texto html. Com login e senha e controle de Bush por grupo de usuário e área de interesse.
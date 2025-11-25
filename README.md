ESP32-CAM HTTP Stream 
========================

 Projeto utilizando o módulo **ESP32-CAM** para iniciar um **servidor HTTP** capaz de fornecer:

*   Página de controle da câmera**
     
*   Transmissão **MJPEG via HTTP** (/stream)
     
*   Captura de imagens **JPEG sob demanda**
     
*   Ajustes de **resolução, brilho, contraste, rotação** etc.     


⚙️ Funcionalidades
------------------

O projeto oferece as seguintes funcionalidades principais:

*   **Inicialização da câmera** OV2640.
    
*   **Conexão à rede Wi-Fi** (SSID/senha configuráveis).
    
*   **Servidor HTTP** integrado.
    
*   **Transmissão MJPEG** contínua via HTTP.
    
*   **Interface web** com controles da câmera.
    
*   Uso de **PSRAM** (Memória RAM Externa) para melhor qualidade e estabilidade.
    

### Ajustes e melhorias

O projeto ainda está em desenvolvimento e as próximas atualizações serão voltadas para as seguintes tarefas:

*   \[x\] Tarefa 1
    
*   \[x\] Tarefa 2
    
*   \[x\] Tarefa 3
    
*   \[ \] **Tarefa 4**
    
*   \[ \] **Tarefa 5**
    

💻 Pré-requisitos 
--------------------

Antes de começar, verifique se você atendeu aos seguintes requisitos:

### Hardware

*   **ESP32-CAM** (AI Thinker ou compatível).
    
*   **Conversor USB-Serial** (FTDI) para programação.
    
*   **Jumper** para colocar **GPIO0 em GND** (modo flash).
    
*   **Fonte 5V ≥ 1A** (Estável e robusta é essencial para o Wi-Fi e a câmera).
    

### Software

*   Você instalou o **Arduino IDE 1.8+ ou 2.x**.
    
*   Você tem o **ESP32 Board Manager** instalado no Arduino IDE.
    
*   A biblioteca esp32-camera (inclusa no core ESP32) é utilizada.
    

🚀 Instalando o ESP32-CAM HTTP Stream
-------------------------------------

Para instalar e configurar o firmware do projeto, siga estas etapas:

### Configuração do Arduino IDE

1.  Instale o **core ESP32** no Board Manager do Arduino IDE.
    
2.  Selecione a placa **"AI Thinker ESP32-CAM"** (ou a placa que corresponda ao seu módulo).
    
3.  Defina a velocidade de upload como **115200** e o **Porta Serial** correto.
    

### Configurar Wi-Fi

No arquivo principal (testeCam.ino), ajuste as credenciais da sua rede Wi-Fi:
```cpp
 const char* ssid = "NOME_DA_REDE";
 const char* password = "SENHA_DA_REDE";   `
```

### Modelo de Câmera 📷

O código está configurado por padrão para o módulo **AI Thinker**. Se estiver usando outro modelo, ajuste a macro no código:

```cpp
 #define CAMERA_MODEL_AI_THINKER // Use o modelo correto para sua placa   `
```

### Gravar o firmware

1.  Conecte o **Conversor USB-Serial** (FTDI) ao ESP32-CAM.
    
2.  Coloque o pino **GPIO0 em GND** (para entrar no modo de gravação/flash).
    
3.  Faça o **Upload** do código via Arduino IDE.
    
4.  Após o upload, remova **GPIO0 do GND** e pressione o botão **RESET** do módulo (ou desconecte/reconecte a alimentação).
    

☕ Usando o ESP32-CAM HTTP Stream
--------------------------------

Para usar o ESP32-CAM HTTP Stream, siga estas etapas:

### 1\. Obter o Endereço IP

1.  Abra o **Serial Monitor** (Baud Rate: **115200**).
    
2.  O **endereço IP** será exibido após a conexão bem-sucedida com a rede Wi-Fi.
    

### 2\. Acessar a Câmera

Abra um navegador web e digite o IP exibido no Serial Monitor (ex: http://192.168.1.100/).

*   Acesse a **Interface Web** para controlar a câmera.
    
*   Acesse o endpoint **/stream** para a transmissão MJPEG.
    

### Endpoints HTTP 🌐

**EndpointDescrição**/**Página web** com painel de controle e preview da câmera./stream**Stream MJPEG** contínuo./captureRetorna um **frame JPEG** sob demanda (se habilitado no código).

### Sobre o Stream 📡

*   **Protocolo:** HTTP
    
*   **Formato:** MJPEG (Múltiplos JPEGs encadeados via **chunked transfer**).
    
*   **Compatibilidade:** Compatível com **Chrome, Firefox, Edge, VLC** e aplicações customizadas.
    

> **Limitações ⚠️:** O stream MJPEG **não é RTSP**. Latência depende da rede Wi-Fi. Resoluções altas **exigem PSRAM**. Fonte instável pode causar resets e travamentos.

📁 Estrutura do Código
----------------------

O fluxo principal do código inclui:

*   **Inicialização da câmera:** Definição dos pinos, resolução, qualidade e buffers.
    
*   **Setup Wi-Fi:** Conexão à rede e impressão do IP.
    
*   **Setup HTTP Server:** Handlers de página, comandos de controle e streaming.
    
*   **Loop principal:** Vazio (loop()); as callbacks do servidor HTTP controlam o fluxo.
    


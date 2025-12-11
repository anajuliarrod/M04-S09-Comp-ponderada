
# Relatório Técnico – Análise de Segurança do Servidor Web ESP32

## 1. Introdução

Este relatório analisa a segurança do exemplo de servidor web local com ESP32, baseado no tutorial “ESP32 Web Server – Arduino IDE”.
O código cria uma página web simples para ligar e desligar saídas digitais do ESP32, mas apresenta alguns pontos fracos que podem ser explorados para ataques dentro da rede local ou, caso seja exposto, pela internet.

---

## 2. Pontos fracos do código (análise estática)

Principais vulnerabilidades observadas no código do servidor:

* **Não há autenticação.**
  O servidor não pede usuário ou senha; qualquer dispositivo na mesma rede que descubra o IP pode acessar a página e chamar diretamente os endereços `/26/on`, `/26/off`, `/27/on` e `/27/off`.

* **Comunicação sem criptografia (HTTP simples).**
  A comunicação ocorre em texto claro, permitindo captura do tráfego.

* **Tratamento de pedidos frágil.**
  O código apenas procura trechos como `"GET /26/on"` dentro de uma string sem validações robustas.

* **Possível travamento por excesso de pedidos.**
  O ESP32 atende um cliente por vez e pode ficar bloqueado, permitindo travamento por conexões lentas ou múltiplas.

---

## 3. Ataque 1 – Controle remoto sem autorização

### 3.1. Descrição e passo a passo

Cenário: o ESP32 está conectado ao roteador local, usando o código padrão do tutorial.

Etapas que um atacante pode realizar:

1. **Descobrir o IP do ESP32**
   Utilizando apps como Fing ou nmap.

2. **Abrir a página web**
   Acessando `http://<ip>`.

3. **Enviar comandos diretamente**

   * `http://<ip>/26/on`
   * `http://<ip>/26/off`
   * `http://<ip>/27/on`
   * `http://<ip>/27/off`

4. **Automatizar o abuso**
   Criar scripts para acionar as saídas repetidamente.

### 3.2. Probabilidade, impacto e risco

* **Probabilidade:** Alta
* **Impacto:** Alto
* **Risco resultante:** **Alto**

---

## 4. Ataque 2 – Travar o ESP32 com muitos pedidos (DoS)

### 4.1. Descrição e passo a passo

Um atacante pode:

* Abrir várias conexões lentas, prendendo o ESP32 por até 2 segundos cada.
* Enviar cabeçalhos HTTP muito grandes.
* Gerar muitos pedidos rapidamente.

Resultado: travamentos, lentidão ou reinicializações.

### 4.2. Probabilidade, impacto e risco

* **Probabilidade:** Média
* **Impacto:** Médio
* **Risco resultante:** **Médio**

---

## 5. Tabela consolidada de ataques (ordenada por risco)

| Título do ataque                                | Probabilidade | Impacto | Risco     |
| ----------------------------------------------- | ------------- | ------- | --------- |
| Controle remoto sem autorização dos GPIOs       | Alta          | Alto    | **Alto**  |
| Travar o ESP32 com muitos pedidos (DoS)         | Média         | Médio   | **Médio** |
| Copiar e repetir comandos HTTP na rede          | Média         | Médio   | **Médio** |
| Descobrir tipo e características do dispositivo | Alta          | Baixo   | **Baixo** |

---

## Referências (ABNT)

RANDOM NERD TUTORIALS. *ESP32 Web Server – Arduino IDE*. 2019. Disponível em: [https://randomnerdtutorials.com/esp32-web-server-arduino-ide/](https://randomnerdtutorials.com/esp32-web-server-arduino-ide/). Acesso em: 9 dez. 2025.

RUI SANTOS. *WiFi_Web_Server_Outputs.ino (ESP32 Web Server – Outputs)*. GitHub: RuiSantosdotme/ESP32-Course. 2020. Disponível em: [https://github.com/RuiSantosdotme/ESP32-Course/blob/master/code/WiFi_Web_Server_Outputs/WiFi_Web_Server_Outputs.ino](https://github.com/RuiSantosdotme/ESP32-Course/blob/master/code/WiFi_Web_Server_Outputs/WiFi_Web_Server_Outputs.ino). Acesso em: 9 dez. 2025.

ARDUINO FORUM. *HTTP in local webserver: what are the risks?* 26 dez. 2023. Disponível em: [https://forum.arduino.cc/t/http-in-local-webserver-what-are-the-risks/1204158](https://forum.arduino.cc/t/http-in-local-webserver-what-are-the-risks/1204158). Acesso em: 9 dez. 2025.

EEVBLOG. *Running a web server on an embedded system – risky?* 14 nov. 2021. Disponível em: [https://www.eevblog.com/forum/embedded-computing/running-a-web-server-on-an-embedded-system-risky/](https://www.eevblog.com/forum/embedded-computing/running-a-web-server-on-an-embedded-system-risky/). Acesso em: 9 dez. 2025.

ESPRESSIF. *SimpleWiFiServer.ino (ESP32 WiFi library example)*. GitHub: espressif/arduino-esp32. 2016. Disponível em: [https://github.com/espressif/arduino-esp32/blob/master/libraries/WiFi/examples/SimpleWiFiServer/SimpleWiFiServer.ino](https://github.com/espressif/arduino-esp32/blob/master/libraries/WiFi/examples/SimpleWiFiServer/SimpleWiFiServer.ino). Acesso em: 9 dez. 2025.

CVEDETAILS. *Espressif Arduino-esp32 security vulnerabilities*. 2024. Disponível em: [https://www.cvedetails.com/product/59120/Espressif-Arduino-esp32.html](https://www.cvedetails.com/product/59120/Espressif-Arduino-esp32.html). Acesso em: 9 dez. 2025.

ABB. *Missing Authentication Vulnerability and its Mitigations*. 2021. Disponível em: [https://search.abb.com/library/Download.aspx?DocumentID=4TZ00000006007](https://search.abb.com/library/Download.aspx?DocumentID=4TZ00000006007). Acesso em: 9 dez. 2025.

---
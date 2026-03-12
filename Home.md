# Cockpit_Drone - Wiki Index

## Visão Geral
Cockpit_Drone é uma aplicação desenvolvida em Object Pascal (Lazarus/Free Pascal) para o controle e monitoramento remoto de drones. O sistema integra dispositivos como joystick, GPS via porta serial, câmera e mapas, apresentando uma interface gráfica central que permite ao usuário interação em tempo real, configurações avançadas de comunicação e controle eficiente do drone.

---

## Estrutura do Projeto

### Módulos Principais

- **main.pas**  
  Interface gráfica principal da aplicação, responsável por:
  - Gerenciar ativação e monitoramento do joystick, drone, GPS, câmera e mapa.
  - Processar comandos do joystick.
  - Controlar a conexão com o drone via formulário de comunicação específico.

- **config.pas**  
  Formulário para:
  - Configuração de parâmetros de comunicação (porta serial, IP, TCP, UDP).
  - Seleção e ativação do joystick.
  - Visualização em tempo real dos eixos e botões do joystick para teste e ajuste.

- **conectioncx10w.pas**  
  Módulo de comunicação TCP/UDP com o drone CX10W, que:
  - Gerencia conexões e eventos de rede.
  - Executa handshake enviando pacotes mágicos iniciais para ativação.
  - Envia periodicamente os dados do joystick para o drone.
  - Trata erros e mantém logs de comunicação.

- **gps.pas**  
  Gerencia comunicação via porta serial com receptor GPS:
  - Recebe e decodifica sentenças padrão NMEA.
  - Apresenta dados de localização, satélites e qualidade do sinal.
  - Mantém interface responsiva durante a captura e processamento de dados.

- **camera.pas**  
  Define um formulário com componentes visuais (grade customizada, imagens e rótulos) para exibição da câmera, atualmente sem lógica implementada.

- **map.pas**  
  Implementa um formulário para exibição gráfica de mapas usando componente em grade, servindo como base visual, sem implementação funcional no código.

- **funcs.pas**  
  Contém a função utilitária `MAPA` para mapeamento linear de valores analógicos em intervalo byte (0-255), fundamental para normalização dos sinais, especialmente dos eixos do joystick.

---

## Funcionalidades Principais

- Controle remoto do drone via joystick com processamento em tempo real.
- Configuração flexível de parâmetros de comunicação serial e de rede.
- Decodificação e exibição de dados GPS através de sentenças NMEA.
- Comunicação via protocolos TCP/UDP para controle do drone.
- Interfaces visuais iniciais para câmera e mapas (a serem completadas).
- Utilitário para normalização de sinais analógicos.

---

## Estado Atual do Desenvolvimento

- Estrutura base e integração dos principais dispositivos funcionando.
- Interface principal e módulo de configuração operacionais.
- Módulos de câmera, mapa e joystick possuem estrutura visual, mas estão sem lógica implementada.
- Função MAPA está presente porém sem tratamento de exceções robusto.
- Recomenda-se avançar em robustez, tratamento de erros, finalização das interfaces visuais e funções complementares.

---

## Instalação

1. Instale Lazarus e o compilador Free Pascal em seu ambiente.  
2. Clone ou faça download dos arquivos-fonte do projeto.  
3. Abra o projeto principal (`main.pas`) no Lazarus IDE.  
4. Compile e execute o projeto.

---

## Contato e Suporte

Para dúvidas, contribuições ou sugestões, entre em contato:  
- Email: marcelomaurinmartins@gmail.com  
- WhatsApp: +55 16 98143-4112

---

## Licença

Este projeto está sob licença livre, permitindo uso, modificação e distribuição do código-fonte conforme condições estabelecidas pela equipe de desenvolvimento. Para detalhes específicos, consulte os mantenedores do projeto.

---

## Site Oficial

Mais informações, documentação e atualizações disponíveis no site:  
[https://maurinsoft.com.br/wp/projetos-open-source/projeto-cockpit-drone/](https://maurinsoft.com.br/wp/projetos-open-source/projeto-cockpit-drone/)

---

## Navegação na Wiki

- [Configuração do Sistema (config)](config)  
- [Controle do Joystick](joystick)  
- [Monitoramento GPS (gps)](gps)  
- [Comunicação com Drone CX10W (conectioncx10w)](conectioncx10w)  
- [Interface Visual da Câmera (camera)](camera)  
- [Visualização de Mapas (map)](map)  
- [Funções Utilitárias (funcs)](funcs)

---

# English version

## Project Overview  
Cockpit_Drone is an application developed in Object Pascal (Lazarus/Free Pascal) for remote drone control and monitoring. It integrates joystick, GPS serial input, camera, and map components, providing a central GUI for real-time interaction, communication configuration, and efficient drone control.

## Project Structure  

- **main.pas**  
  Main GUI managing joystick, drone, GPS, camera, and map control and monitoring.  
- **config.pas**  
  Form for communication parameters and joystick configuration with real-time input visualization.  
- **conectioncx10w.pas**  
  TCP/UDP communication manager for CX10W drone, handling handshake and joystick data transmission.  
- **gps.pas**  
  GPS serial reading, NMEA sentence decoding, and display of location and signal quality.  
- **camera.pas**  
  Visual form for camera data, no logic implemented yet.  
- **map.pas**  
  Form for map display using grid component, logic pending.  
- **funcs.pas**  
  Contains `MAPA` function for linear mapping of analog input to byte range.

## Features  

- Real-time drone control via joystick.  
- Flexible serial and network communication parameters.  
- GPS data processing and display.  
- Robust TCP/UDP communication with drone.  
- Initial visual interfaces for camera and map.  
- Analog signal normalization utility.

## Current Development Status  

- Basic device integration and infrastructure functional.  
- Main UI and configuration modules operational.  
- Camera, map, and joystick modules lack functional code.  
- MAPA function lacks robust error checking.  
- Further development needed for robustness, error handling, and feature completion.

## Installation

Follow same steps as Portuguese section.

## Contact

Email: marcelomaurinmartins@gmail.com  
WhatsApp: +55 16 98143-4112

## License

Free use, modification and distribution under terms defined by developers.

## Official Site

[https://maurinsoft.com.br/wp/projetos-open-source/projeto-cockpit-drone/](https://maurinsoft.com.br/wp/projetos-open-source/projeto-cockpit-drone/)

---

# Versión en Español

## Visión General  
Cockpit_Drone es una aplicación desarrollada en Object Pascal (Lazarus/Free Pascal) para control remoto y monitoreo de drones. Integra joystick, entrada serial GPS, cámara y mapas, ofreciendo una interfaz gráfica central para gestionar y visualizar el estado del dron y sus periféricos.

## Estructura del Proyecto  

- **main.pas**  
  Interfaz principal para control y monitoreo de joystick, dron, GPS, cámara y mapas.  
- **config.pas**  
  Formulario para configuración de parámetros de comunicación y joystick con visualización en tiempo real.  
- **conectioncx10w.pas**  
  Gestión TCP/UDP con dron CX10W, incluyendo handshake y envío de datos de joystick.  
- **gps.pas**  
  Lectura serial GPS, decodificación NMEA y visualización de posición y señal.  
- **camera.pas**  
  Formulario visual para cámara, sin lógica implementada actualmente.  
- **map.pas**  
  Formulario para visualización de mapas con componente grid, pendiente lógica funcional.  
- **funcs.pas**  
  Función `MAPA` para mapeo lineal de señales analógicas a rango byte.

## Funcionalidades  

- Control remoto en tiempo real vía joystick.  
- Parámetros flexibles de comunicación serial y de red.  
- Procesamiento y presentación de datos GPS.  
- Comunicación robusta TCP/UDP con dron.  
- Interfaces visuales básicas para cámara y mapa.  
- Utilitario para normalización de señales analógicas.

## Estado Actual  

- Infraestructura y dispositivos integrados funcionales.  
- Módulos principales y de configuración en operación.  
- Módulos cámara, mapa y joystick sin código funcional.  
- Función MAPA sin robustez en manejo de errores.  
- Se recomienda mejorar estabilidad y completar funcionalidades.

## Instalación

Igual a las secciones anteriores.

## Contacto

Email: marcelomaurinmartins@gmail.com  
WhatsApp: +55 16 98143-4112

## Licencia

Uso libre bajo términos determinados por el equipo desarrollador.

## Sitio Oficial

[https://maurinsoft.com.br/wp/projetos-open-source/projeto-cockpit-drone/](https://maurinsoft.com.br/wp/projetos-open-source/projeto-cockpit-drone/)

---
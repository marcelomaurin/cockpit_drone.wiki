# Configuração do Sistema - Cockpit_Drone Wiki

## Visão Geral da Configuração / Configuration Overview / Visión General de Configuración

Esta página detalha o módulo de configuração do sistema Cockpit_Drone, responsável pelo ajuste dos parâmetros essenciais para a comunicação, seleção e monitoramento do joystick, GPS e rede para controle remoto do drone. Por meio da interface gráfica, o usuário pode configurar dispositivos, visualizar dados em tempo real e ativar ou desativar funcionalidades do sistema.

This page details the configuration module of the Cockpit_Drone system, responsible for adjusting essential parameters for communication, joystick selection and monitoring, GPS, and network setup for remote drone control. Through the graphical user interface, users can configure devices, view real-time data, and enable or disable system functionalities.

Esta página detalla el módulo de configuración del sistema Cockpit_Drone, encargado de ajustar parámetros esenciales para la comunicación, selección y monitoreo del joystick, GPS y red para el control remoto del dron. A través de la interfaz gráfica, el usuario puede configurar dispositivos, visualizar datos en tiempo real y activar o desactivar funcionalidades del sistema.

---

## Componentes e Funções Principais / Main Components and Functions / Componentes y Funciones Principales

- **Seleção de Dispositivo Joystick (cbDevice):**  
  Permite escolher o dispositivo joystick ativo entre as opções disponíveis detectadas pelo sistema.

- **Ativação do Joystick (ckJoyActive):**  
  Habilita ou desabilita a leitura e uso do joystick selecionado. Isso ativa ou desativa o controle em tempo real via joystick.

- **Visualização dos Eixos (lbX, lbY, lbZ):**  
  Displays atualizados em tempo real mostrando os valores dos eixos X, Y e Z do joystick, convertidos para uma escala 0-255 por norma do sistema.

- **Indicadores Visuais dos Botões (advButton0 a advButton5):**  
  LEDs virtuais que mostram o estado dos primeiros seis botões do joystick, acendendo quando pressionados.

- **Configuração da Porta Serial GPS:**  
  Campos de texto e controles para definir parâmetros de comunicação com o receptor GPS, incluindo porta serial, baud rate, bits de dados, flow control, paridade e stop bits.

- **Configuração da Rede (IP, TCP e UDP):**  
  Define os parâmetros de conexão de rede usada para comunicação TCP/UDP com o drone, incluindo IP e portas.

- **Ativação do GPS (ckbGPS):**  
  Checkbox para ativar ou desativar a leitura de dados GPS via porta serial.

- **Modo de Teste (ckTest):**  
  Quando ativado, permite verificar e visualizar em tempo real o funcionamento do joystick sem necessidade da conexão com o drone.

- **Timer de Atualização do Joystick (timerJoystick):**  
  Executa periodicamente a rotina que lê o estado atual dos eixos e botões do joystick, atualizando a interface.

---

## Fluxo de Operação / Operation Flow / Flujo de Operación

1. **Inicialização:**  
   Ao abrir o formulário, o sistema inicializa variáveis e prepara a interface para receber as configurações do usuário.

2. **Seleção e Ativação do Joystick:**  
   O usuário escolhe o dispositivo joystick disponível e ativa o controle. O sistema desativa temporariamente o joystick anterior no módulo principal (frmMain), alterna para o novo dispositivo e o ativa.

3. **Configuração de Comunicações:**  
   O usuário define parâmetros para porta serial (usar com GPS), assim como IP e portas TCP/UDP para comunicação de rede com o drone.

4. **Monitoramento em Tempo Real:**  
   Quando ativado, o timerJoystick atualiza os valores dos eixos e botões do joystick, exibindo-os nos indicadores visuais da interface para o operador acompanhar.

5. **Ativação do GPS:**  
   Via checkbox, o usuário pode habilitar a comunicação com o receptor GPS, usando os parâmetros configurados para leitura e decodificação.

6. **Modo de Teste:**  
   Possibilita testar o funcionamento do joystick independente da conexão com drone, facilitando ajustes e calibrações.

---

## Exemplo de Código Importante / Important Code Example / Ejemplo de Código Importante

```pascal
procedure Tfrmconfig.ckJoyActiveChange(Sender: TObject);
begin
  frmMain.SdpoJoystick1.Active := false;
  if cbDevice.ItemIndex = 0 then
    frmMain.SdpoJoystick1.DeviceWin := dwJoystickID1
  else
    frmMain.SdpoJoystick1.DeviceWin := dwJoystickID2;
  frmMain.SdpoJoystick1.Active := true;
end;

procedure Tfrmconfig.timerJoystickTimer(Sender: TObject);
var
  X, Y, Z: integer;
begin
  X := MAPA(0, 65535, 0, 255, frmMain.SdpoJoystick1.Axis[0].ToDouble);
  Y := MAPA(0, 65535, 0, 255, frmMain.SdpoJoystick1.Axis[1].ToDouble);
  Z := MAPA(0, 65535, 0, 255, frmMain.SdpoJoystick1.Axis[2].ToDouble);

  lbX.Caption := IntToStr(X);
  lbY.Caption := IntToStr(Y);
  lbZ.Caption := IntToStr(Z);

  if frmMain.SdpoJoystick1.Buttons[0].ToBoolean then advButton0.State := lsOn else advButton0.State := lsOff;
  // Similar para os outros botões advButton1 a advButton5...
end;
```

---

## Considerações e Observações / Considerations and Notes / Consideraciones y Notas

- A interface permite configuração dinâmica e monitoramento facilitado, essenciais para um controle preciso do drone.

- A função MAPA (presente na unit funcs.pas) é usada para converter valores crus dos eixos do joystick para uma escala padrão compatível com o protocolo de comando.

- Alguns eventos e botões estão reservados para implementação futura, mostrando potencial para expansão do sistema.

- A configuração está integrada com o formulário principal da aplicação (frmMain), garantindo coerência em tempo de execução e facilitando ativação/desativação dos dispositivos.

---

## Contacto / Contact / Contacto

Para dúvidas ou suporte, entrar em contato com a equipe de desenvolvimento via:

- Email: marcelomaurinmartins@gmail.com  
- WhatsApp: +55 16 98143-4112

---

# System Configuration - Cockpit_Drone Wiki

[O conteúdo acima traduzido para o inglês, mantendo a mesma estrutura, componentes, fluxo, exemplos e observações.]

---

# Configuración del Sistema - Wiki de Cockpit_Drone

[Se incluye aquí la traducción al español del contenido anterior, detallando los componentes principales, flujo de operación, ejemplos de código y consideraciones.]

---
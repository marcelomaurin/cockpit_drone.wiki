# Comunicação com Drone CX10W - Cockpit_Drone Wiki

## Visão Geral da Comunicação / Communication Overview / Visión General de la Comunicación

O módulo `conectioncx10w.pas` é responsável pela comunicação entre o sistema Cockpit_Drone e o drone CX10W, utilizando conexões de rede TCP e UDP. Ele gerencia o handshake inicial, envia pacotes mágicos para ativar funcionalidades específicas do drone, e transmite em tempo real os comandos do joystick para controle remoto eficiente.

The `conectioncx10w.pas` module handles communication between the Cockpit_Drone system and the CX10W drone using TCP and UDP network connections. It manages the initial handshake, sends magic packets to enable drone-specific functionalities, and transmits joystick commands in real-time for effective remote control.

El módulo `conectioncx10w.pas` gestiona la comunicación entre el sistema Cockpit_Drone y el drone CX10W mediante conexiones de red TCP y UDP. Administra el handshake inicial, envía paquetes mágicos para activar funcionalidades específicas del drone, y transmite en tiempo real los comandos del joystick para un control remoto efectivo.

---

## Principais Funcionalidades / Main Features / Funcionalidades Principales

- **Gerenciamento da conexão TCP e UDP:**  
  Utiliza os componentes `LTCPComponent` e `LUDPComponent` da biblioteca lNet para estabelecer, aceitar, monitorar e desconectar conexões TCP e UDP, incluindo tratamento de erros.

- **Envio inicial de pacotes mágicos (handshake):**  
  Sequência de pacotes fixos (`magicBytesCtrl`, `magicBytesVideo1A`, `magicBytesVideo1B`, `magicBytesVideo2`) é enviada via TCP para liberar funcionalidades específicas, especialmente relacionadas à ativação do vídeo e controle do drone.

- **Monitoramento e envio dos dados do joystick:**  
  Um timer (`timerJoystick`) verifica periodicamente se houve alteração nos eixos (X, Y, Z) e nos botões (B1 a B6) do joystick. Caso haja, um pacote contendo esses dados é enviado via UDP ao drone, com cálculo do checksum para garantir a integridade.

- **Interface gráfica para monitoramento:**  
  Labels exibem IP, portas TCP/UDP, estado atual da conexão, e um memo (`meLog`) registra logs detalhados para diagnóstico.

- **Tratamento de erros:**  
  Em eventos de erro nas conexões TCP/UDP, o joystick é desativado e o estado da conexão é atualizado para evitar envios incorretos.

- **Integração com formulário principal:**  
  Os dados para os comandos do joystick são obtidos diretamente do formulário principal (`frmMain`), garantindo sincronização dos estados.

---

## Funcionamento Detalhado / Detailed Operation / Funcionamiento Detallado

1. **Configuração:**  
   O método `PegaConfiguracao` lê as configurações de IP e portas TCP/UDP da interface de configurações (`frmconfig`), aplicando-as aos componentes TCP/UDP.

2. **Início do Handshake:**  
   O método `InicioHandShake` estabelece as conexões TCP e UDP com os parâmetros configurados. Ao conectar via TCP, é enviado o pacote mágico inicial com pausas para garantir o correto processamento do drone.

3. **Envio dos Pacotes Mágicos:**  
   `sendMagicPackets` envia os arrays pré-definidos que ativam funções do drone. Envio adicional de pacotes de vídeo ocorre via métodos comentados (`sendMagicPacketsVideo1` e `sendMagicPacketsVideo2`), demonstrando possibilidade futura de expansão.

4. **Ativação do Joystick e Envio de Dados:**  
   Após handshake, o joystick é ativado (`AtivaJoystick`), habilitando o timer que monitora e envia atualizações de comando.

5. **Envio Contínuo dos Comandos:**  
   O timer executa `timerJoystickTimer`, que detecta mudanças nos valores atuais dos comandos e dispara `sendGamepadData` quando necessário, construindo o pacote UDP com eixos, botões e checksum.

6. **Cálculo de Checksum:**  
   Verifica a integridade dos dados somando os bytes do pacote e limitando-o a um byte valido, inserindo no pacote antes do envio.

7. **Gestão de Eventos de Rede:**  
   Eventos de conexão aceita, desconexão, erro, e recepção são tratados para gestão da interface e tomada de ações pertinente, como desativar joystick em caso de falhas.

8. **Logs para acompanhamento:**  
   O memo `meLog` mantém registros com carimbo de data/hora e detalhes das operações, facilitando depuração e monitoramento.

---

## Trechos de Código Relevantes / Relevant Code Snippets / Fragmentos de Código Relevantes

- **Evento de conexão TCP que inicia o handshake:**

```pascal
procedure TfrmConectionCX10W.LTCPComponent1Connect(aSocket: TLSocket);
begin
  lbStateConection.Caption := 'Connection open';
  sendMagicPackets();
  sleep(1000);
  Application.ProcessMessages;
  // Envio comentado de pacotes de vídeo
  sleep(1000);
  Application.ProcessMessages;
  AtivaJoystick();
  FrmMain.AtivouDrone();
  Application.ProcessMessages;
end;
```

- **Timer que verifica alterações no joystick e envia comandos:**

```pascal
procedure TfrmConectionCX10W.timerJoystickTimer(Sender: TObject);
var
  mudou: boolean;
begin
  mudou := false;
  if X <> frmMain.X then
  begin
    X := frmMain.X;
    mudou := true;
  end;
  // Mesma lógica para Y, Z, B1..B6    
  if mudou then
    sendGamepadData();
end;
```

- **Envio dos dados do joystick via UDP com cálculo do checksum:**

```pascal
procedure TfrmConectionCX10W.sendGamepadData();
var
  DataArray: array[0..7] of byte;
begin
  if not Error then
  begin
    // Prepara os dados com eixos e botões
    // Calcula checksum para o último byte

    if LUDPComponent1.Active then
    begin
      LUDPComponent1.Send(DataArray, Length(DataArray));
      meLog.Append(DateTimeToStr(Now) + ':' + info);
    end
    else
    begin
      meLog.Append(DateTimeToStr(Now) + ': UDP Error');
      Error := true;
    end;
  end;
end;
```

---

## Considerações Técnicas e Importância / Technical Considerations and Importance / Consideraciones Técnicas e Importancia

- **Precisa do envio correto e ordenado dos pacotes mágicos** para estabelecer a conexão e liberar recursos no drone, especialmente vídeo.

- **O uso de timer para envio apenas em caso de alteração otimiza o tráfego** e mantém controle eficiente.

- **Respostas a erros nas conexões asseguram robustez e estabilidade** do sistema.

- **A integração direta com o formulário principal garante sincronização dos estados do joystick com a comunicação.**

- **A interface com logs detalhados facilita testes, diagnóstico e manutenção do sistema.**

---

## Adaptação e Extensibilidade / Adaptation and Extensibility / Adaptación y Extensibilidad

- Embora focado no CX10W, pode ser adaptado para outros drones com protocolos semelhantes modificando a unidade de conexão e pacotes.

- Parâmetros configuráveis facilitam personalização para diferentes ambientes e equipamentos.

---

## Referências / References / Referencias

- Fonte: `conectioncx10w.pas`  
- Formulário principal: `main.pas`  
- Configurações: `config.pas`  
- Função utilitária `MAPA`: `funcs.pas`

---

## Contato / Contact / Contacto

Para dúvidas técnicas e colaborações relacionadas à comunicação com drone CX10W, contate:  
- Email: marcelomaurinmartins@gmail.com  
- WhatsApp: +55 16 98143-4112


---

# Drone CX10W Communication - Cockpit_Drone Wiki

[Equivalent technical content and explanations translated to English]

---

# Comunicación con Drone CX10W - Wiki de Cockpit_Drone

[Contenido técnico equivalente en español siguiendo la estructura y detalles anteriores]
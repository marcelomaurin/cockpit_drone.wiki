# Controle do Joystick - Cockpit_Drone Wiki

## Visão Geral / Overview / Visión General

Esta seção documenta o controle e gerenciamento do joystick dentro do projeto Cockpit_Drone, um sistema integrado para controle e monitoramento remoto de drones. O joystick é o principal dispositivo de entrada para comandos do drone, e seu controle envolve a leitura periódica dos eixos analógicos e botões digitais, mapeamento dos valores, ativação/desativação do dispositivo e integração com o sistema de comunicação com o drone.

This section documents joystick control and management within the Cockpit_Drone project, an integrated system for remote control and monitoring of drones. The joystick is the primary input device for drone commands; its management includes periodic reading of analog axes and digital buttons, value mapping, device activation/deactivation, and integration with drone communication.

Esta sección documenta el control y gestión del joystick en el proyecto Cockpit_Drone, un sistema integrado para control y monitoreo remoto de drones. El joystick es el dispositivo principal para controlar el dron y su gestión incluye la lectura periódica de ejes analógicos y botones digitales, mapeo de valores, activación/desactivación e integración con la comunicación con el dron.

---

## Componentes e Funcionalidades Principais / Main Components and Functionality / Componentos y Funcionalidades Principales

- **Leitura do Joystick (main.pas)**  
  - Uso do componente `TSdpoJoystick` para acesso ao hardware do joystick.  
  - Timer (`timerJoystick`) dispara periodicamente a rotina de leitura dos eixos X, Y, Z e dos botões B1 até B6.  
  - Valores dos eixos são inicialmente capturados no intervalo bruto [0..65535].  
  - Função `MAPA` (definida em `funcs.pas`) converte e normaliza esses valores para o intervalo byte [0..255], compatível com o protocolo do drone.  
  - Estados dos botões são lidos como booleanos para atualizar indicadores visuais (LEDs virtuais no formulário).  
  - Atualiza variáveis internas que representam o estado atual a ser enviado via comunicação com o drone.

- **Ativação e Desativação do Joystick (main.pas e config.pas)**  
  - Procedimentos `AtivaJoystick` e `DesativaJoystick` em `main.pas` controlam o estado do dispositivo físico.  
  - Em `config.pas`, checkbox `ckJoyActive` permite ativar/desativar o joystick.  
  - A seleção do dispositivo joystick pode ser feita entre dispositivos disponíveis, via `cbDevice`.

- **Visualização e Feedback do Joystick (config.pas e main.pas)**  
  - Labels e LEDs mostram em tempo real valores dos eixos e estados dos botões.  
  - Mudança visual das setas indica pressões e movimentos.  
  - Displays numéricos para valores convertidos dos eixos (ex.: `ledrotor1`, `ledrotor2`, `ledrotor3`).

- **Integração com a Comunicação do Drone (conectioncx10w.pas)**  
  - Estado atualizado dos eixos e botões é utilizado na comunicação UDP para controle remoto.  
  - Envio otimizado: só transmite quando há alteração de valores.  
  - Inclusão de checksum para garantir integridade dos dados transmitidos.

- **Tratamento de Eventos e Erros**  
  - Ativação/desativação segura para evitar erros e conflitos no acesso ao hardware joystick.  
  - Timer ativo somente durante uso efetivo para eficiência.  
  - Atualização constante dos indicadores visuais e suporte a logs para facilitar diagnóstico.

---

## Fluxo de Operação / Operation Flow / Flujo de Operación

1. **Configuração Inicial:**  
   O usuário seleciona via interface (em `config.pas`) o dispositivo joystick desejado.

2. **Ativação do Joystick:**  
   O joystick é ativado no formulário principal (`main.pas`) pelo método `AtivaJoystick`, que também ativa o `timerJoystick`.

3. **Leitura Periódica via Timer:**  
   O timer executa o seguinte a cada ciclo:  
   - Lê os valores brutos dos eixos analógicos do joystick.  
   - Normaliza esses valores usando a função `MAPA` para faixa 0..255.  
   - Atualiza variáveis internas e os estados dos botões.  
   - Atualiza a interface visual com LEDs, setas e displays numéricos.

4. **Envio de Dados ao Drone:**  
   O módulo de comunicação (`conectioncx10w.pas`) consulta esses valores e envia os comandos ao drone via UDP, conforme protocolo.

5. **Desativação do Joystick:**  
   Ao desabilitar, o timer é parado, o joystick desativado e elementos visuais atualizados para indicar o estado.

---

## Trechos de Código Relevantes / Relevant Code Snippets / Fragmentos de Código Relevantes

- **Ativando o Joystick (main.pas):**

```pascal
procedure TfrmMain.AtivaJoystick();
begin
  try
    SdpoJoystick1.Active := true;
    AdvJoystick.State := lsOn;
    AdvJoystick.Blink := false;
    timerJoystick.Enabled := true;
    X := refJoy; // valor padrão para os eixos
    Y := refJoy;
    Z := refJoy;
  except
    AdvJoystick.State := lsOff;
    AdvJoystick.Blink := false;
    Beep; // notificação de erro
  end;
end;
```

- **Timer de atualização dos valores do joystick (main.pas):**

```pascal
procedure TfrmMain.timerJoystickTimer(Sender: TObject);
var
  X0, Y0, Z0: double;
begin
  X0 := MAPA(0, 65535, 0, 255, SdpoJoystick1.Axis[0].ToSingle);
  Y0 := MAPA(0, 65535, 0, 255, SdpoJoystick1.Axis[1].ToSingle);
  Z0 := MAPA(0, 65535, 0, 255, SdpoJoystick1.Axis[2].ToSingle);

  // Atualiza valores internos para controle incremental
  if SdpoJoystick1.Buttons[0].ToBoolean then B1 := 255 else B1 := 0;
  // Repetir para B2..B6

  // Atualiza displays e indicadores visuais
  ledrotor1.Caption := IntToStr(X);
  ledrotor2.Caption := IntToStr(Y);
  ledrotor3.Caption := IntToStr(Z);
end;
```

- **Alteração do dispositivo joystick (config.pas):**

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
```

- **Atualização de eixos e botões na interface (config.pas):**

```pascal
procedure Tfrmconfig.timerJoystickTimer(Sender: TObject);
var
  X, Y, Z: Integer;
begin
  X := MAPA(0, 65535, 0, 255, frmMain.SdpoJoystick1.Axis[0].ToDouble);
  Y := MAPA(0, 65535, 0, 255, frmMain.SdpoJoystick1.Axis[1].ToDouble);
  Z := MAPA(0, 65535, 0, 255, frmMain.SdpoJoystick1.Axis[2].ToDouble);

  lbX.Caption := IntToStr(X);
  lbY.Caption := IntToStr(Y);
  lbZ.Caption := IntToStr(Z);

  advButton0.State := IfThen(frmMain.SdpoJoystick1.Buttons[0].ToBoolean, lsOn, lsOff);
  // Similar para advButton1... advButton5
end;
```

---

## Considerações Finais / Final Considerations / Consideraciones Finales

- A unidade `joystick.pas` está vazia atualmente, indicando que toda a lógica reside nas unidades `main.pas` e `config.pas`.

- O controle de joystick é crucial para a operação remota do drone, integrando hardware, normalização de sinais, interface visual e comunicação.

- Futuras melhorias podem incluir calibração avançada, tratamento de exceções, suporte a múltiplos modelos de joystick e interfaces mais completas.

- A modularidade e integração entre formulários facilitam manutenção e evolução do sistema.

---

## Referências / References / Referencias

- Formulário principal `main.pas` – Gerenciamento e leitura do joystick.  
- Formulário de configuração `config.pas` – Visualização e ativação do joystick.  
- Comunicação de dados `conectioncx10w.pas` – Envio dos comandos ao drone.  
- Função utilitária de mapeamento `MAPA` em `funcs.pas` – Normalização dos valores.

---

## Contato / Contact / Contacto

Para dúvidas, sugestões ou colaboração:  
- Email: marcelomaurinmartins@gmail.com  
- WhatsApp: +55 16 98143-4112

---
# Monitoramento GPS - Cockpit_Drone Wiki

## Visão Geral / Overview / Visión General

O módulo GPS do Cockpit_Drone é responsável por gerenciar a comunicação e o monitoramento dos dados provenientes de um receptor GPS conectado via porta serial. Ele realiza a leitura contínua dos dados em formato NMEA, decodifica mensagens padrão desses dispositivos, e apresenta informações relevantes sobre localização, satélites e qualidade do sinal ao usuário por meio de interface gráfica.

The GPS module of Cockpit_Drone handles communication and monitoring of data from a GPS receiver connected by serial port. It continuously reads NMEA-format data, decodes standard messages, and displays relevant location, satellite, and signal quality info to the user through a graphical interface.

El módulo GPS de Cockpit_Drone gestiona la comunicación y monitoreo de datos recibidos de un receptor GPS conectado por puerto serial. Lee continuamente datos en formato NMEA, decodifica mensajes estándar y muestra información relevante sobre ubicación, satélites y calidad de señal mediante una interfaz gráfica.

---

## Componentes Principais / Main Components / Componentes Principales

- **TfrmGPS (formulário principal GPS)**  
  Contém componentes visuais como:  
  - `GPSSignalPlot` — gráfico para visualização da intensidade do sinal dos satélites.  
  - `GPSSkyPlot` — representação gráfica da posição dos satélites no céu.  
  - `GPSTarget` — indica o satélite alvo ou posição atual.  
  - Labels para exibir latitude, longitude e horário UTC de mensagens NMEA específicas.  
  - `Memo` para registro textual e log dos dados NMEA recebidos.  
  - `PageControl` para organizar abas com logs, satélites, sinais e localização.

- **Comunicação Serial:**  
  - `TSdpoSerial` para recepção dos dados da porta serial configurada.  
  - `TGPSPortConnected` gerencia conexão e status da porta.  
  
- **Decodificação NMEA:**  
  - `TNMEADecode` processa sentenças NMEA recebidas, identificando mensagens como GGA, GSA, RMC, GLL, entre outras.

---

## Funcionamento / Functioning / Funcionamiento

1. **Configuração da Porta Serial:**  
   No evento `FormShow`, o sistema lê as configurações da interface (ex: porta, baudrate, bits de dados, controle de fluxo, stop bits) e configura a porta serial via componente `TSdpoSerial`.

2. **Ativação do GPS:**  
   Se a opção GPS estiver habilitada (checkbox em `frmconfig`), a porta serial é aberta e o componente de conexão GPS é ativado. A aplicação principal é notificada para atualizar o estado do GPS.

3. **Recepção dos Dados:**  
   No evento `SdpoSerial1RxData`, dados recebidos pela porta serial são concatenados num buffer. Ao detectar o fim de sentença NMEA (caractere `#13`), a sentença é extraída e passada ao decodificador. Sentenças completas também são adicionadas ao memo para visualização e depuração.

4. **Decodificação e Processamento:**  
   O evento `NMEADecode1NMEA` trata diversas mensagens NMEA, extraindo informações como latitude, longitude, qualidade do fix, velocidade, data/hora UTC e status. Exemplos de mensagens processadas: GGA, GSA, RMC, GLL, WPL, PGRM, etc.

5. **Exibição dos Dados:**  
   Parte da interface exibe valores como latitude, longitude e hora em formato legível. Componentes gráficos atualizam os dados de sinal e posição dos satélites. Alguns elementos visuais estão preparados, porém parcialmente comentados, indicando potencial para melhorias futuras.

6. **Interface Responsiva:**  
   A função `Application.ProcessMessages` é usada para manter a UI responsiva durante a leitura contínua dos dados da porta serial.

---

## Trechos de Código Relevantes / Relevant Code Snippets / Fragmentos de Código Relevantes

- **Configuração e Abertura da Porta Serial:**

```pascal
procedure TfrmGPS.FormShow(Sender: TObject);
begin
  try
    SdpoSerial1.Close;
    SdpoSerial1.Device := frmconfig.edSerialPort.Text;
    SdpoSerial1.BaudRate := TBaudRate(frmconfig.cbBaudrate.ItemIndex);
    SdpoSerial1.DataBits := TDataBits(frmconfig.cbDatabits.ItemIndex);
    SdpoSerial1.FlowControl := TFlowControl(frmconfig.rgFlowControl.ItemIndex);
    SdpoSerial1.StopBits := TStopBits(frmConfig.rgStopbit.ItemIndex);
    if frmconfig.ckbGPS.Checked then
    begin
      GPSPortConnected1.OpenPort;
      GPSPortConnected1.DoShow;
      frmmain.AtivaGPS();
    end;
  except
    frmmain.DesativaGPS();
  end;
end;
```

- **Recepção e Bufferização dos Dados da Porta Serial:**

```pascal
procedure TfrmGPS.SdpoSerial1RxData(Sender: TObject);
var
  InString: string;
  posicao: integer;
  cmd: string;
begin
  InString := SdpoSerial1.ReadData;
  if InString = '' then exit;
  buffer := buffer + InString;
  NMEADecode1.Sentence := InString;
  posicao := pos(#13, buffer);
  if (posicao > 0) then
  begin
    cmd := copy(buffer, 1, posicao);
    if (cmd <> '') then
    begin
      memo1.Lines.Append(DateTimeToStr(Now) + ': Buffer:' + cmd);
      buffer := copy(buffer, posicao + 1, Length(buffer));
    end;
  end;
  Application.ProcessMessages;
end;
```

- **Processamento das Mensagens NMEA:**

```pascal
procedure TfrmGPS.NMEADecode1NMEA(Sender: TObject; NMEA: TNMEADecode);
var
  dLat, dLong: double;
begin
  case NMEA.MessageType of
    GLLMsg:
      with NMEA.GLL do
      begin
        dLat := abs(StrToFloat(LatitudeDegree));
        dLong := abs(StrToFloat(LongitudeDegree));
        lblGLLLat.Caption := Format('%9.6f', [dLat]) + ' (' + LatHemis + ')';
        lblGLLLong.Caption := Format('%9.6f', [dLong]) + ' (' + LongHemis + ')';
        lblGLLTime.Caption := UTCTime;
        // Status e outras informações podem ser exibidas aqui
      end;
    // Outros tipos de mensagens tratados similamente
  end;
end;
```

---

## Observações e Considerações / Notes and Considerations / Observaciones y Consideraciones

- O sistema suporta múltiplos formatos e mensagens padrão NMEA, o que facilita compatibilidade com diversos receptores GPS.

- Algumas áreas da interface visual estão preparadas mas comentadas, indicando potencial para futuras melhorias e detalhamento da apresentação dos dados.

- O uso de bufferização e detecção de fim de sentença assegura o processamento correto mesmo com dados vindos em fragmentos.

- A separação da configuração via formulário `frmconfig` permite ajustar facilmente os parâmetros da porta serial e habilitar/desabilitar o GPS.

- A integração com a aplicação principal (`frmmain`) permite manejo centralizado do estado do GPS dentro do sistema.

---

## Contato / Contact / Contacto

Em caso de dúvidas ou para contribuir com o desenvolvimento do módulo GPS, contate:  
- Email: marcelomaurinmartins@gmail.com  
- WhatsApp: +55 16 98143-4112

---
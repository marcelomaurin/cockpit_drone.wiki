# Funções Utilitárias - Cockpit_Drone Wiki

## Visão Geral / Overview / Visión General

O módulo de funções utilitárias (`funcs.pas`) do projeto Cockpit_Drone contém implementações básicas para auxiliar na manipulação e normalização de dados analógicos provenientes de periféricos como joysticks. Sua principal função é realizar o mapeamento linear de valores de um intervalo numérico para outro, facilitando a conversão e adaptação dos sinais para faixas adequadas de uso interno ou envio para dispositivos (como drones).

The utility functions module (`funcs.pas`) in the Cockpit_Drone project contains basic implementations to assist in handling and normalizing analog data from peripherals like joysticks. Its main function performs linear mapping of values from one numeric range to another, easing conversion and adaptation of signals to appropriate ranges for internal use or device communication (such as drones).

El módulo de funciones utilitarias (`funcs.pas`) del proyecto Cockpit_Drone contiene implementaciones básicas para ayudar en la manipulación y normalización de datos analógicos provenientes de periféricos como joysticks. Su función principal es realizar un mapeo lineal de valores de un intervalo numérico a otro, facilitando la conversión y adaptación de señales para rangos adecuados de uso interno o envío a dispositivos (como drones).

---

## Função MAPA / MAPA Function / Función MAPA

### Propósito

Implementa um mapeamento linear similar à função `map` presente na linguagem Arduino, onde um valor em um intervalo de entrada é convertido proporcionalmente para um valor correspondente em outro intervalo de saída. É amplamente usada para normalizar valores analógicos brutos, por exemplo, dos eixos do joystick, para um intervalo controlável (por exemplo, 0 a 255).

Implements a linear mapping similar to Arduino's `map` function, where a value in an input range is proportionally converted into a corresponding value in another output range. It is widely used to normalize raw analog values, e.g., from joystick axes, to a manageable range (e.g., 0 to 255).

Implementa un mapeo lineal similar a la función `map` de Arduino, donde un valor en un rango de entrada es proporcionalmente convertido a un valor correspondiente en otro rango de salida. Se utiliza principalmente para normalizar valores analógicos crudos, por ejemplo, de los ejes del joystick, a un rango manejable (por ejemplo, 0 a 255).

### Assinatura da Função

```pascal
function MAPA(X0, X1, Y0, Y1, valueX: real): byte;
```

- `X0`, `X1`: limites do intervalo de entrada.  
- `Y0`, `Y1`: limites do intervalo de saída.  
- `valueX`: valor a ser mapeado do intervalo de entrada para o intervalo de saída.  
- Retorna um valor `byte` no intervalo 0-255 (com restrição implícita).

### Implementação

A função calcula o valor mapeado com a fórmula linear:

```
valor := ((valueX * (Y1 - Y0)) / (X1 - X0)) + Y0;
```

E retorna o valor truncado como `byte`, garantindo estar dentro do intervalo 0-255 pelo uso de `and $FF`:

```pascal
function MAPA(X0, X1, Y0, Y1, valueX: real): byte;
var
  valor: double;
begin
  valor := (((valueX * (Y1 - Y0)) / (X1 - X0)) + Y0);
  result := byte(trunc(valor) and $FF);
end;
```

### Considerações Importantes

- **Ausência de Verificação**: Não há proteção contra divisão por zero caso `X1 = X0`, o que pode causar erro em tempo de execução. Também não há tratamento para valores de `valueX` fora do intervalo `[X0, X1]`, o que pode resultar em truncamento ou comportamento inesperado.  
- **Retorno em `byte`**: O resultado é forçado ao intervalo de 0 a 255, já que o tipo byte tem esse limite, ideal para comunicação com dispositivos que esperam valores nessa escala (exemplo: controle do drone).  
- **Simplicidade e Reutilização**: A função é simples e está isolada em uma unidade própria para que possa ser reutilizada facilmente em diferentes partes do projeto, especialmente para normalizar leituras analógicas provenientes do joystick ou sensores.

### Importância no Projeto

A função `MAPA` é utilizada em rotinas que leem o estado do joystick e outros dispositivos analógicos, convertendo as leituras brutas para valores discretos usados no controle e comunicação com o drone. Essa conversão é fundamental para garantir que os comandos enviados estejam dentro de limites operacionais aceitáveis e padronizados, facilitando o processamento e evitando valores fora do esperado.

---

## Contato / Contact / Contacto

Para dúvidas, sugestões ou colaboração sobre as funções utilitárias ou outros aspectos do projeto:  
- Email: marcelomaurinmartins@gmail.com  
- WhatsApp: +55 16 98143-4112

---
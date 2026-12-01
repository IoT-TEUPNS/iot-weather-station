# 🌰 Estação Meteorológica IoT para Monitoramento de Cajueiro

Projeto da disciplina de **Internet das Coisas (IoT)**: uma estação meteorológica baseada em **NodeMCU ESP8266** que monitora as condições ambientais de uma plantação de **cajueiro** e envia os dados em tempo real para a nuvem (**ThingSpeak**), permitindo acompanhar o clima da lavoura e antecipar riscos como doenças fúngicas e perdas na floração.

> 🚧 **Status:** em desenvolvimento. O código está escrito em **C** com o **ESP8266 RTOS SDK** (framework ESP-IDF para ESP8266) e está sendo validado em protótipo físico. A versão inicial, em Arduino/C++ para ESP32, foi substituída por esta.

---

## 📑 Sumário

- [Objetivo](#-objetivo)
- [Por que monitorar o cajueiro?](#-por-que-monitorar-o-cajueiro)
- [Condições de referência para o cultivo do caju](#-condições-de-referência-para-o-cultivo-do-caju)
- [Como a estação monitora a plantação](#-como-a-estação-monitora-a-plantação)
- [Explicação do projeto](#-explicação-do-projeto)
- [Hardware utilizado](#-hardware-utilizado)
- [Mapeamento de pinos](#-mapeamento-de-pinos)
- [Arquitetura do sistema](#-arquitetura-do-sistema)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Campos do ThingSpeak](#-campos-do-thingspeak)
- [Dependências](#-dependências)
- [Configuração e execução](#-configuração-e-execução)
- [Parâmetros do código](#-parâmetros-do-código)
- [Calibração dos sensores](#-calibração-dos-sensores)
- [Segurança das credenciais](#-segurança-das-credenciais)
- [Limitações conhecidas](#-limitações-conhecidas)
- [Melhorias futuras](#-melhorias-futuras)
- [Conclusão](#-conclusão)
- [Equipe](#-equipe)
- [Licença](#-licença)
- [Referências](#-referências)

---

## 🎯 Objetivo

Coletar continuamente dados de **temperatura, umidade, pressão atmosférica, qualidade do ar e presença de chuva** na área de cultivo de cajueiros, disponibilizando-os em um painel online e acionando alertas locais (LED e buzzer) quando há chuva.

## 🌱 Por que monitorar o cajueiro?

O cajueiro (*Anacardium occidentale* L.) é uma cultura tropical típica do Nordeste brasileiro, adaptada a temperaturas elevadas e a um período seco bem definido. O clima influencia diretamente a produção: a quantidade e a distribuição das chuvas, bem como a temperatura durante a **floração e a frutificação**, podem afetar a produtividade. Condições climáticas também favorecem doenças, como o **oídio** (cujo desenvolvimento é influenciado por temperatura e umidade) e a **resinose**, associada a fatores de solo e clima.

Monitorar o microclima da plantação ajuda o produtor a:

- Identificar períodos de **risco para doenças**;
- Planejar **manejo, pulverizações e colheita** com base em dados reais;
- Acompanhar a **variação do clima** ao longo do ciclo da cultura;
- Detectar **fumaça/poluentes** no ar (ex.: queimadas próximas).

## 🌤️ Condições de referência para o cultivo do caju

Os valores abaixo são **referências gerais** extraídas de publicações da Embrapa Agroindústria Tropical (ver [Referências](#-referências)) e podem variar conforme a variedade (ex.: cajueiro-anão precoce) e a região. Devem ser validados com um técnico agrícola.

| Fator | Condição de referência | Observações |
|---|---|---|
| **Temperatura** | Clima tropical quente; médias anuais de ~26 a 28 °C nas áreas produtoras do semiárido | Temperaturas elevadas coincidindo com floração e frutificação podem reduzir a produção |
| **Umidade relativa** | Médias anuais de ~60 a 70% nos polos produtores (ex.: Mossoró-RN, 68,9%) | Umidade alta e temperaturas amenas (~23 °C) favorecem o oídio |
| **Precipitação** | **800 a 1.000 mm/ano** com até 6 meses secos, ou **1.500 a 2.000 mm/ano** com 4 a 5 meses secos | A quantidade e a concentração das chuvas influenciam a produção |
| **Altitude e vento** | Preferencialmente baixas altitudes | Acima de ~500 m, noites frias e ventos fortes favorecem epidemias de oídio |
| **Solo** | Profundo e bem drenado | Condições de solo e clima influenciam doenças como a resinose |

O auge da produção do cajueiro no Nordeste ocorre no segundo semestre, durante a estação seca.

## 📡 Como a estação monitora a plantação

Cada sensor da estação está ligado a uma necessidade da cultura:

| Sensor | Variável | Como ajuda no monitoramento do cajueiro |
|---|---|---|
| **DHT11** | Temperatura e umidade relativa | Verifica se o clima está dentro da faixa de referência e sinaliza risco de doenças quando a umidade fica alta |
| **BMP180** | Pressão atmosférica (absoluta e ao nível do mar) | Queda brusca de pressão pode indicar **aproximação de chuva ou instabilidade**, útil para planejar o manejo |
| **Sensor de chuva** | Presença de chuva | Detecta chuva em tempo real, especialmente crítica na floração/frutificação; aciona **LED e buzzer** locais |
| **MQ-135** | Qualidade do ar (PPM estimado) | Indica presença de fumaça e poluentes, como queimadas no entorno |

### 🚦 Faixas de referência para alertas (proposta do grupo)

Valores sugeridos pela equipe para interpretar os dados no painel. **Não são valores oficiais** e devem ser ajustados com orientação agronômica:

| Variável | ✅ Adequado | ⚠️ Atenção | 🔴 Crítico |
|---|---|---|---|
| Temperatura | 24–32 °C | 20–24 °C ou 32–35 °C | < 20 °C ou > 35 °C |
| Umidade relativa | 60–80% | 80–85% | > 85% na floração |
| Chuva | Sem chuva | Chuva fora da floração | Chuva na floração/frutificação |
| Pressão | Estável | Queda gradual | Queda brusca (possível chuva) |

## 🔍 Explicação do projeto

O sistema funciona em três etapas:

1. **Leitura:** a cada **15 s** o ESP8266 lê o DHT11 (temperatura e umidade), o BMP180 (pressão) e o MQ-135 (qualidade do ar). O sensor de chuva é verificado a cada **100 ms** e, quando detecta chuva, liga o LED e o buzzer locais.
2. **Envio:** os dados são enviados por Wi-Fi, via HTTP POST, para 6 campos de um canal do ThingSpeak.
3. **Decisão:** o produtor acompanha os gráficos, compara as leituras com as faixas de referência do caju e decide ações de manejo, como pulverização e planejamento da colheita.

A pressão relativa é calculada a partir da altitude do local, e o histórico fica salvo na nuvem, permitindo analisar o comportamento do clima ao longo do ciclo da cultura.

Se o DHT11 falhar em uma leitura, a temperatura enviada passa a ser a do BMP180. Se o Wi-Fi não conectar, a estação continua lendo os sensores e acionando o alerta de chuva, apenas sem enviar dados.

## 🔧 Hardware utilizado

Os componentes fazem parte do **kit de iniciante IoT** utilizado na disciplina *(preencher com o nome e o modelo exato do kit)*:

- 1× **NodeMCU ESP8266** (ESP-12E/ESP-12F)
- 1× Sensor de temperatura e umidade **DHT11**
- 1× Sensor de pressão barométrica **BMP180** (I²C, endereço `0x77`)
- 1× Sensor de qualidade do ar **MQ-135**
- 1× **Sensor de chuva** (saída digital)
- 1× **LED** de alerta + resistor
- 1× **Buzzer** (acionado por nível lógico, ligado/desligado)
- Protoboard e jumpers
- Rede Wi-Fi **2,4 GHz** com acesso à internet (o ESP8266 não conecta em 5 GHz)

## 📌 Mapeamento de pinos

Os pinos são definidos em `main/app_config.h`. **Confirme com a ligação física antes de energizar o kit.**

| Componente | Pino NodeMCU | GPIO | Observação |
|---|---|---|---|
| DHT11 (dados) | **D4** | GPIO 2 | Linha com pull-up; o GPIO 2 precisa estar em nível alto na inicialização |
| BMP180 (SCL) | **D1** | GPIO 5 | I²C por software/driver do SDK |
| BMP180 (SDA) | **D2** | GPIO 4 | |
| Sensor de chuva (digital) | **D5** | GPIO 14 | Nível `LOW` = chuva detectada |
| LED de alerta de chuva | **D6** | GPIO 12 | |
| Buzzer | **D7** | GPIO 13 | |
| MQ-135 (saída analógica) | **A0** | ADC | ADC de **10 bits** (0–1023); veja [Calibração](#-calibração-dos-sensores) |

Alimentação: DHT11 e BMP180 em **3,3 V**; MQ-135 normalmente em 5 V (pino `VU`/`VIN` do NodeMCU).

## 🏗️ Arquitetura do sistema

```
┌──────────────┐
│    DHT11     │──┐
├──────────────┤  │
│    BMP180    │──┤        ┌──────────┐   Wi-Fi / HTTP    ┌─────────────┐   ┌──────────────┐
├──────────────┤  ├──────▶ │ ESP8266  │ ────────────────▶ │ ThingSpeak  │──▶│ Gráficos e   │
│   MQ-135     │──┤        └────┬─────┘      (POST)        │   (nuvem)   │   │ dashboard    │
├──────────────┤  │             │                         └─────────────┘   └──────────────┘
│ Sensor chuva │──┘             ▼
└──────────────┘        LED + Buzzer (alerta local)
```

**Fluxo de funcionamento:**

1. O ESP8266 inicializa os sensores (chuva, DHT11, MQ-135 e BMP180) e conecta-se ao Wi-Fi (timeout de 30 s).
2. O sensor de chuva é verificado a cada **100 ms**; ao detectar chuva, o LED e o buzzer são acionados.
3. A cada **15 segundos**, os sensores (DHT11, MQ-135 e BMP180) são lidos.
4. Os dados são exibidos no **monitor serial** e, se houver Wi-Fi, enviados ao **ThingSpeak** via HTTP POST.

> O ThingSpeak gratuito exige no mínimo **15 s** entre atualizações. Como cada ciclo leva um pouco mais que 15 s (a leitura do DHT11 e do BMP180 e o envio HTTP têm atrasos próprios), o intervalo real fica ligeiramente acima do mínimo. Se o canal rejeitar atualizações, aumente `WEATHER_INTERVAL_MS`.

## 🗂️ Estrutura do repositório

```
iot-weather-station/
└── nodemcu_esp8266/            # versão em C (ESP8266 RTOS SDK)
    ├── CMakeLists.txt          # projeto ESP-IDF
    ├── sdkconfig               # gerado pelo menuconfig (NÃO versionar)
    └── main/
        ├── CMakeLists.txt      # componentes e dependências
        ├── Kconfig.projbuild   # menu "Weather station configuration"
        ├── app_config.h        # pinos, altitude, intervalo e calibração
        ├── weather_station.h   # structs e protótipos
        ├── app_main.c          # laço principal
        ├── dht11.c             # driver do DHT11
        ├── bmp180.c            # driver do BMP180 (I²C)
        ├── mq135.c             # leitura do ADC e cálculo de PPM
        ├── rain.c              # sensor de chuva, LED e buzzer
        ├── wifi.c              # conexão Wi-Fi (modo estação)
        └── thingspeak.c        # envio HTTP POST
```

> A pasta `build/` é gerada na compilação e **não deve** ser enviada ao GitHub (veja [Segurança das credenciais](#-segurança-das-credenciais)).
> *(Se a versão antiga em Arduino/ESP32 ainda estiver no repositório, citar aqui a pasta onde ela está.)*

## 📊 Campos do ThingSpeak

| Campo | Variável | Unidade |
|---|---|---|
| `field1` | Umidade relativa | % |
| `field2` | Temperatura (DHT11, ou BMP180 se o DHT11 falhar) | °C |
| `field3` | Pressão relativa (ao nível do mar) | hPa |
| `field4` | Pressão absoluta | hPa |
| `field5` | Qualidade do ar (MQ-135) | PPM |
| `field6` | Status de chuva | `0` = chuva / `1` = sem chuva |

## 📚 Dependências

O projeto **não usa bibliotecas externas**: os drivers do DHT11, do BMP180 e do MQ-135 foram escritos em C no próprio repositório. Os componentes usados vêm do **ESP8266 RTOS SDK**:

`esp_http_client`, `esp8266`, `esp_event`, `nvs_flash`, `tcpip_adapter` e `pthread`.

## 🚀 Configuração e execução

### 1. Preparar o ambiente (uma vez só)

Instale o **ESP8266 RTOS SDK** e a toolchain `xtensa-lx106-elf`, seguindo o guia oficial: [ESP8266 RTOS SDK — Get Started](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/index.html).

Em resumo:

```bash
git clone --recursive https://github.com/espressif/ESP8266_RTOS_SDK.git
export IDF_PATH=$PWD/ESP8266_RTOS_SDK
python -m pip install --user -r $IDF_PATH/requirements.txt
# adicione o bin/ da toolchain xtensa-lx106-elf ao PATH (conforme o guia)
```

No Windows, o guia oficial usa o ambiente **MSYS2**. *(Informar aqui a versão do SDK usada pela equipe.)*

### 2. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/iot-weather-station.git
cd iot-weather-station/nodemcu_esp8266
```

### 3. Criar o canal no ThingSpeak

Crie um canal no [ThingSpeak](https://thingspeak.com) com **6 campos** (conforme a tabela acima) e copie a **Write API Key**.

### 4. Configurar Wi-Fi e API key

As credenciais **não ficam no código**: são definidas no `menuconfig`.

```bash
idf.py menuconfig
```

Entre em **Weather station configuration** e preencha:

- **Wi-Fi SSID**
- **Wi-Fi password**
- **ThingSpeak write API key**

Em **Serial flasher config**, confira a porta serial (`/dev/ttyUSB0` no Linux, `COMx` no Windows).

> 📶 Se usar o hotspot de um celular, ative a banda **2,4 GHz** (no iPhone, "Maximizar compatibilidade"), pois o ESP8266 não enxerga redes de 5 GHz.

### 5. Ajustar a altitude

Edite `main/app_config.h` com a altitude do local da plantação, usada no cálculo da pressão relativa:

```c
#define WEATHER_ALTITUDE_M  400.5   // em metros
```

### 6. Compilar, gravar e monitorar

```bash
idf.py build
idf.py -p /dev/ttyUSB0 flash      # Windows: -p COM3
idf.py -p /dev/ttyUSB0 monitor    # Windows: -p COM3
```

Ou tudo de uma vez: `idf.py -p /dev/ttyUSB0 flash monitor`.

O monitor serial usa **74880 baud** (taxa do boot do ESP8266). Se aparecer lixo na tela, confirme esse valor. Para sair do monitor, use `Ctrl + ]`.

Saída esperada a cada ciclo:

```
I (...) weather: humidity=65.0% temp=28.4C abs=967.12hPa rel=1013.25hPa air=12.3ppm rain=1
I (...) thingspeak: HTTP status: 200
```

## ⚙️ Parâmetros do código

Definidos em `main/app_config.h`:

| Parâmetro | Valor atual | Descrição |
|---|---|---|
| `WEATHER_ALTITUDE_M` | `400.5` | Altitude do local (m), para a pressão relativa |
| `WEATHER_INTERVAL_MS` | `15000` | Intervalo entre leituras e envios (ms) |
| `BMP180_I2C_ADDRESS` | `0x77` | Endereço I²C do BMP180 |
| `MQ135_R0_KOHM` | `10.55` | R0 do MQ-135 (kΩ), precisa ser calibrado |
| `MQ135_LOAD_RESISTOR_KOHM` | `10.0` | Resistor de carga do módulo (kΩ) |
| `MQ135_ADC_FULL_SCALE_V` | `1.0` | Fundo de escala do ADC (V) |
| `THINGSPEAK_URL` | `http://api.thingspeak.com/update` | Endpoint de envio |

## 🎛️ Calibração dos sensores

- **MQ-135:** utiliza a curva `log10(Rs/R0) = m·log10(ppm) + b`, com `m = -0.3376`, `b = 0.7165` e `R0 = 10.55`. O valor de **R0** deve ser recalibrado em ar limpo, após o pré-aquecimento do sensor (recomendado de 24 a 48 h na primeira utilização). O ADC do ESP8266 tem **10 bits (0–1023)** e o pino A0 do NodeMCU aceita no máximo **3,3 V** (a placa já tem um divisor interno para o ADC de 1 V do chip). Como o módulo MQ-135 costuma ser alimentado com 5 V, **confirme que a saída analógica não passa de 3,3 V** (use um divisor de tensão) e ajuste `MQ135_ADC_FULL_SCALE_V` e `MQ135_R0_KOHM` conforme a placa e o módulo usados.
- **BMP180:** a pressão relativa depende da **altitude** configurada (`WEATHER_ALTITUDE_M`).
- **DHT11:** precisão aproximada de ±2 °C e ±5% de umidade.

## 🔐 Segurança das credenciais

O `sdkconfig` gerado pelo `menuconfig` guarda o SSID, a senha do Wi-Fi e a API key **em texto puro**. Por isso:

1. **Nunca** envie o `sdkconfig` nem o `sdkconfig.old` ao GitHub.
2. Crie um `.gitignore` na pasta `nodemcu_esp8266/`:

   ```gitignore
   build/
   sdkconfig
   sdkconfig.old
   ```

3. Se as credenciais já foram publicadas, **trocar a senha do Wi-Fi e gerar uma nova Write API Key no ThingSpeak** é obrigatório: apagar o arquivo depois não remove o valor do histórico do Git.

Os valores padrão do `Kconfig.projbuild` são apenas *placeholders* (`YOUR_WIFI_SSID`, etc.). A comunicação com o ThingSpeak usa **HTTP** (sem TLS), então a API key trafega sem criptografia; isso é aceitável para um projeto acadêmico, mas não para produção.

## ⚠️ Limitações conhecidas

- O **DHT11** é um sensor de baixo custo e de precisão limitada; para uso em campo, considere o DHT22 ou SHT31.
- O **MQ-135** fornece uma estimativa de PPM, não uma medição de gases específicos.
- O ADC do ESP8266 tem só **1 entrada e 10 bits**, e o MQ-135 precisa de cuidado com o nível de tensão (veja [Calibração](#-calibração-dos-sensores)).
- Se o DHT11 ou o BMP180 falharem, os campos correspondentes são enviados como `0`; o ThingSpeak não distingue isso de uma leitura real.
- O envio usa **HTTP sem TLS**.
- O ESP8266 só conecta em redes **2,4 GHz**.
- O projeto ainda **não possui sensor de umidade do solo**, importante para o manejo hídrico.
- As faixas de alerta são **propostas do grupo**, ainda não validadas por um técnico agrícola.

## 🔮 Melhorias futuras

- [x] Migração do código para **C** (ESP-IDF/ESP8266 RTOS SDK)
- [x] Buzzer ativado junto com o LED quando há chuva
- [ ] Validação completa no protótipo físico
- [ ] Enviar ao ThingSpeak somente leituras válidas (sem `0` em caso de falha)
- [ ] Usar HTTPS no envio
- [ ] Adicionar **sensor de umidade do solo**
- [ ] Adicionar **sensor de luminosidade (LDR/BH1750)** e **anemômetro**
- [ ] Alertas automáticos (e-mail/Telegram) quando houver risco de doenças ou chuva na floração
- [ ] Alimentação por **painel solar + bateria** para uso em campo
- [ ] Caixa de proteção contra intempéries (IP65)
- [ ] Substituir o DHT11 por sensor de maior precisão
- [ ] Avaliar migração para ESP32 (mais ADCs, 12 bits e melhor desempenho)

## ✅ Conclusão

O projeto mostra que uma solução de baixo custo, baseada em ESP8266 e ThingSpeak, consegue acompanhar as variáveis climáticas que mais pesam na floração e na frutificação do cajueiro. Os dados ajudam a antecipar riscos, como doenças favorecidas por chuva e umidade, e a planejar o manejo com base em medições reais, em vez de apenas na percepção do produtor.

Como limitações, o DHT11 tem precisão reduzida, o MQ-135 apenas estima PPM, o ADC do ESP8266 é limitado e ainda não há sensor de umidade do solo. Os próximos passos são validar o protótipo físico, melhorar o tratamento de falhas de leitura e implementar alertas automáticos.

## 👥 Equipe

| Nome | Função |
|---|---|
| Pedro Renan | Função |
| José Eric | 
| Samilly Sousa | 
| João Pedro | 
| Vitor André | 

**Disciplina:** Internet das Coisas (IoT)
**Instituição:** *UFC*
**Professor(a):** *Juan Sebastian Toquicas*

## 📄 Licença

Este projeto é de uso acadêmico. Defina aqui a licença desejada

## 📖 Referências

### Embrapa

ALVES, E. S. et al. **Efeito das condições edafoclimáticas na ocorrência da resinose do cajueiro**. Fortaleza: Embrapa Agroindústria Tropical, 2015. (Boletim de Pesquisa e Desenvolvimento, 100).

AGUIAR, M. J. N. et al. **Zoneamento pedoclimático para a cultura do cajueiro no Estado da Bahia**. Fortaleza: Embrapa Agroindústria Tropical, 2003. (Boletim de Pesquisa e Desenvolvimento, 13).

FROTA, P. C. E.; PARENTE, J. I. G. Clima e fenologia. In: ARAÚJO, J. P. P.; SILVA, V. V. (Org.). **Cajucultura: modernas técnicas de produção**. Fortaleza: Embrapa-CNPAT, 1995. p. 43-54.

MARTINS, M. V. V.; LIMA, J. S. **Flutuação do inóculo nas epidemias de oídio do cajueiro-anão**. Fortaleza: Embrapa Agroindústria Tropical, 2025. (Boletim de Pesquisa e Desenvolvimento, 256).

OLIVEIRA, F. N. S.; AQUINO, A. R. L. **Solos e aptidão edafoclimática para a cultura do cajueiro no município de Grajaú-MA**. Fortaleza: Embrapa Agroindústria Tropical, 1999. (Comunicado Técnico, 36).

### Livros de IoT

*(Preencher no padrão ABNT com os livros usados na disciplina)*

SOBRENOME, Nome. **Título do livro de IoT**. Edição. Cidade: Editora, Ano.

SOBRENOME, Nome. **Título do livro de IoT**. Edição. Cidade: Editora, Ano.

### Kit e documentação técnica

FABRICANTE. **Nome do kit de iniciante IoT**: material e guia de uso. Ano.

ESPRESSIF. Datasheet do ESP8266; ESPRESSIF. **ESP8266 RTOS SDK Programming Guide**; BOSCH SENSORTEC. Datasheet do BMP180; AOSONG. Datasheet do DHT11; HANWEI. Datasheet do MQ-135; MATHWORKS. Documentação do ThingSpeak.

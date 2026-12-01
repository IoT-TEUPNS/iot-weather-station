# 🌰 Estação Meteorológica IoT para Monitoramento de Cajueiro

Projeto da disciplina de **Internet das Coisas (IoT)**: uma estação meteorológica baseada em **ESP32** que monitora as condições ambientais de uma plantação de **cajueiro** e envia os dados em tempo real para a nuvem (**ThingSpeak**), permitindo acompanhar o clima da lavoura e antecipar riscos como doenças fúngicas e perdas na floração.

> 🚧 **Status:** em desenvolvimento. A versão inicial foi escrita em Arduino/C++ e está sendo migrada para C e validada em protótipo físico.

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
- [Campos do ThingSpeak](#-campos-do-thingspeak)
- [Bibliotecas necessárias](#-bibliotecas-necessárias)
- [Configuração e execução](#-configuração-e-execução)
- [Calibração dos sensores](#-calibração-dos-sensores)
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

1. **Leitura:** a cada 20 s a ESP32 lê o DHT11 (temperatura e umidade), o BMP180 (pressão) e o MQ-135 (qualidade do ar). O sensor de chuva é verificado continuamente e aciona o LED de alerta local.
2. **Envio:** os dados são enviados por Wi-Fi, via HTTP POST, para 6 campos de um canal do ThingSpeak, respeitando o intervalo mínimo de 15 s do plano gratuito.
3. **Decisão:** o produtor acompanha os gráficos, compara as leituras com as faixas de referência do caju e decide ações de manejo, como pulverização e planejamento da colheita.

A pressão relativa é calculada a partir da altitude do local, e o histórico fica salvo na nuvem, permitindo analisar o comportamento do clima ao longo do ciclo da cultura.

## 🔧 Hardware utilizado

Os componentes fazem parte do **kit de iniciante IoT** utilizado na disciplina *(preencher com o nome e o modelo exato do kit)*:

- 1× **ESP32-WROOM** (DevKit)
- 1× Sensor de temperatura e umidade **DHT11**
- 1× Sensor de pressão barométrica **BMP180** (I²C)
- 1× Sensor de qualidade do ar **MQ-135**
- 1× **Sensor de chuva** (saída digital)
- 1× **LED** de alerta + resistor
- 1× **Buzzer piezo**
- Protoboard e jumpers
- Rede Wi-Fi com acesso à internet

## 📌 Mapeamento de pinos

| Componente | Pino ESP32 | Observação |
|---|---|---|
| DHT11 (dados) | **GPIO 4** | |
| MQ-135 (saída analógica) | **GPIO 34** | Pino somente de entrada, ADC de 12 bits (0–4095) |
| Sensor de chuva (digital) | **GPIO 5** | Nível `LOW` = chuva detectada |
| LED de alerta de chuva | **GPIO 18** | |
| Buzzer piezo | **GPIO 19** | |
| BMP180 (SDA / SCL) | **GPIO 21 / GPIO 22** | Pinos I²C padrão da ESP32 |

## 🏗️ Arquitetura do sistema

```
┌──────────────┐
│    DHT11     │──┐
├──────────────┤  │
│    BMP180    │──┤        ┌─────────┐   Wi-Fi / HTTP    ┌─────────────┐   ┌──────────────┐
├──────────────┤  ├──────▶ │  ESP32  │ ────────────────▶ │ ThingSpeak  │──▶│ Gráficos e   │
│   MQ-135     │──┤        └────┬────┘      (POST)        │   (nuvem)   │   │ dashboard    │
├──────────────┤  │             │                         └─────────────┘   └──────────────┘
│ Sensor chuva │──┘             ▼
└──────────────┘        LED + Buzzer (alerta local)
```

**Fluxo de funcionamento:**

1. A ESP32 conecta-se ao Wi-Fi.
2. O sensor de chuva é verificado **continuamente**; ao detectar chuva, o LED é aceso.
3. A cada **20 segundos**, os sensores (DHT11, MQ-135 e BMP180) são lidos.
4. Os dados são exibidos no **monitor serial** e enviados ao **ThingSpeak** via HTTP POST.

> O intervalo de 20 s respeita o mínimo de **15 s** entre atualizações exigido pela conta gratuita do ThingSpeak.

## 📊 Campos do ThingSpeak

| Campo | Variável | Unidade |
|---|---|---|
| `field1` | Umidade relativa | % |
| `field2` | Temperatura (DHT11) | °C |
| `field3` | Pressão relativa (ao nível do mar) | hPa |
| `field4` | Pressão absoluta | hPa |
| `field5` | Qualidade do ar (MQ-135) | PPM |
| `field6` | Status de chuva | `0` = chuva / `1` = sem chuva |

## 📚 Bibliotecas necessárias

Instale pela Arduino IDE (Gerenciador de Bibliotecas) ou pelo PlatformIO:

- `WiFi.h` e `HTTPClient.h` (já incluídas no core da ESP32)
- `Wire.h` (já incluída)
- **DHT sensor library** (Adafruit)
- **SFE_BMP180** (SparkFun)

## 🚀 Configuração e execução

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
   cd NOME-DO-REPOSITORIO
   ```

2. **Crie um canal no [ThingSpeak](https://thingspeak.com)** com 6 campos (conforme a tabela acima) e copie a **Write API Key**.

3. **Configure as credenciais** no código (⚠️ nunca publique credenciais reais no GitHub; o ideal é usar um arquivo `secrets.h` listado no `.gitignore`):
   ```cpp
   const char* ssid = "SEU_WIFI";
   const char* pass = "SUA_SENHA";
   String apiKey   = "SUA_WRITE_API_KEY";
   ```

4. **Ajuste a altitude** do local da plantação, usada no cálculo da pressão relativa:
   ```cpp
   #define ALTITUDE 262.0   // em metros
   ```

5. **Selecione a placa** `ESP32 Dev Module`, escolha a porta COM e faça o upload.

6. **Abra o Monitor Serial** em `115200 baud` para acompanhar as leituras e o status do envio.

### 🧪 Modo de teste (dados simulados)

O código possui um bloco de **dados mock** para testar a comunicação com o ThingSpeak sem os sensores conectados. Para usar os sensores reais, **remova ou comente** o bloco marcado como `DADOS MOCK PARA TESTE SEM SENSORES`.

## 🎛️ Calibração dos sensores

- **MQ-135:** utiliza a curva `log10(Rs/R0) = m·log10(ppm) + b`, com `m = -0.3376`, `b = 0.7165` e `R0 = 10.55`. O valor de **R0** deve ser recalibrado em ar limpo, após o pré-aquecimento do sensor (recomendado de 24 a 48 h na primeira utilização).
- **BMP180:** a pressão relativa depende da **altitude** configurada (`ALTITUDE`).
- **DHT11:** precisão aproximada de ±2 °C e ±5% de umidade.

## ⚠️ Limitações conhecidas

- O **DHT11** é um sensor de baixo custo e de precisão limitada; para uso em campo, considere o DHT22 ou SHT31.
- O **MQ-135** fornece uma estimativa de PPM, não uma medição de gases específicos.
- O **MQ-135** costuma ser alimentado com 5 V, mas os pinos ADC da ESP32 suportam no máximo **3,3 V**. Use um **divisor de tensão** na saída analógica para proteger a placa.
- O alarme sonoro (`tone()`) está **desativado** no código base, pois exige `ledcWrite` na ESP32.
- O projeto ainda **não possui sensor de umidade do solo**, importante para o manejo hídrico.
- As faixas de alerta são **propostas do grupo**, ainda não validadas por um técnico agrícola.

## 🔮 Melhorias futuras

- [ ] Migração completa do código para **C** (ESP-IDF) e validação no protótipo físico
- [ ] Ativar o buzzer com `ledcWrite` / PWM
- [ ] Adicionar **sensor de umidade do solo**
- [ ] Adicionar **sensor de luminosidade (LDR/BH1750)** e **anemômetro**
- [ ] Alertas automáticos (e-mail/Telegram) quando houver risco de doenças ou chuva na floração
- [ ] Alimentação por **painel solar + bateria** para uso em campo
- [ ] Caixa de proteção contra intempéries (IP65)
- [ ] Substituir o DHT11 por sensor de maior precisão

## ✅ Conclusão

O projeto mostra que uma solução de baixo custo, baseada em ESP32 e ThingSpeak, consegue acompanhar as variáveis climáticas que mais pesam na floração e na frutificação do cajueiro. Os dados ajudam a antecipar riscos, como doenças favorecidas por chuva e umidade, e a planejar o manejo com base em medições reais, em vez de apenas na percepção do produtor.

Como limitações, o DHT11 tem precisão reduzida, o MQ-135 apenas estima PPM e ainda não há sensor de umidade do solo. Os próximos passos são migrar o código para C, validar o protótipo físico, ativar o alarme sonoro e implementar alertas automáticos.

## 👥 Equipe

| Nome | Função |
|---|---|
| Nome do integrante | Função |
| Nome do integrante | Função |

**Disciplina:** Internet das Coisas (IoT)
**Instituição:** *(preencher)*
**Professor(a):** *(preencher)*

## 📄 Licença

Este projeto é de uso acadêmico. Defina aqui a licença desejada (ex.: [MIT](https://opensource.org/licenses/MIT)).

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

*(Preencher com o nome e o fabricante do kit de iniciante IoT utilizado)*

FABRICANTE. **Nome do kit de iniciante IoT**: material e guia de uso. Ano.

ESPRESSIF. Datasheet do ESP32; BOSCH SENSORTEC. Datasheet do BMP180; AOSONG. Datasheet do DHT11; HANWEI. Datasheet do MQ-135; MATHWORKS. Documentação do ThingSpeak.

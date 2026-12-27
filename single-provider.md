# Single-provider workflows

[CompleteTech LLC](README.md) · [Workflow data](workflows.csv) · [Unique phase costs](phases.csv)

Each phase shows the full price and the portion spent on output tokens. **Output USD is included in the total.** The last column reprices the same tokens without caching. A dash marks a step outside that workflow. Scores use 24 held-out tests.

## OpenAI

| Plan | Implement | Review 1 | Review 2 | Review 3 | Total USD | Output USD | Tests | Full input price |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| Astra<br>$0.183952<br>Output $0.10804 | Luna<br>$0.0023935<br>Output $0.001046 | — | — | — | **$0.1863455** | $0.109086<br>4,793 tokens | 24/24 | $0.1863455 |
| Astra<br>$0.183952<br>Output $0.10804 | Terra<br>$0.024902<br>Output $0.0108 | — | — | — | **$0.208854** | $0.11884<br>4,861 tokens | 24/24 | $0.208854 |
| Astra<br>$0.183952<br>Output $0.10804 | Luna<br>$0.0023935<br>Output $0.001046 | Terra<br>$0.028329<br>Output $0.012105 | — | — | **$0.2146745** | $0.121191<br>7,214 tokens | 24/24 | $0.2146745 |
| Astra<br>$0.183952<br>Output $0.10804 | Sol<br>$0.054384<br>Output $0.02321 | — | — | — | **$0.238336** | $0.13125<br>5,022 tokens | 24/24 | $0.238336 |
| Astra<br>$0.183952<br>Output $0.10804 | Luna<br>$0.0023935<br>Output $0.001046 | Sol<br>$0.060114<br>Output $0.0247 | — | — | **$0.2464595** | $0.133786<br>7,263 tokens | 24/24 | $0.2464595 |
| Astra<br>$0.183952<br>Output $0.10804 | Terra<br>$0.024902<br>Output $0.0108 | Sol<br>$0.058804<br>Output $0.02336 | — | — | **$0.267658** | $0.1422<br>7,197 tokens | 24/24 | $0.267658 |
| Astra<br>$0.183952<br>Output $0.10804 | Luna<br>$0.0023935<br>Output $0.001046 | Terra<br>$0.028329<br>Output $0.012105 | Sol<br>$0.059426<br>Output $0.02386 | — | **$0.2741005** | $0.145051<br>9,600 tokens | 24/24 | $0.2741005 |
| Astra<br>$0.183952<br>Output $0.10804 | Luna<br>$0.0023935<br>Output $0.001046 | Sol<br>$0.060114<br>Output $0.0247 | Astra<br>$0.132136<br>Output $0.00504 | — | **$0.3785955** | $0.138826<br>7,389 tokens | 24/24 | $0.3785955 |
| Astra<br>$0.183952<br>Output $0.10804 | Astra<br>$0.199208<br>Output $0.09012 | — | — | — | **$0.38316** | $0.19816<br>4,954 tokens | 24/24 | $0.38316 |
| Astra<br>$0.183952<br>Output $0.10804 | Luna<br>$0.0023935<br>Output $0.001046 | Astra<br>$0.223304<br>Output $0.09724 | — | — | **$0.4096495** | $0.206326<br>7,224 tokens | 24/24 | $0.4096495 |
| Astra<br>$0.183952<br>Output $0.10804 | Terra<br>$0.024902<br>Output $0.0108 | Astra<br>$0.219224<br>Output $0.09304 | — | — | **$0.428078** | $0.21188<br>7,187 tokens | 24/24 | $0.428078 |
| Astra<br>$0.183952<br>Output $0.10804 | Luna<br>$0.0023935<br>Output $0.001046 | Terra<br>$0.028329<br>Output $0.012105 | Astra<br>$0.222752<br>Output $0.09608 | — | **$0.4374265** | $0.217271<br>9,616 tokens | 24/24 | $0.4374265 |
| Astra<br>$0.183952<br>Output $0.10804 | Sol<br>$0.054384<br>Output $0.02321 | Astra<br>$0.217776<br>Output $0.09148 | — | — | **$0.456112** | $0.22273<br>7,309 tokens | 24/24 | $0.456112 |
| Astra<br>$0.183952<br>Output $0.10804 | Terra<br>$0.024902<br>Output $0.0108 | Sol<br>$0.058804<br>Output $0.02336 | Astra<br>$0.218064<br>Output $0.0916 | — | **$0.485722** | $0.2338<br>9,487 tokens | 24/24 | $0.485722 |
| Astra<br>$0.183952<br>Output $0.10804 | Luna<br>$0.0023935<br>Output $0.001046 | Terra<br>$0.028329<br>Output $0.012105 | Sol<br>$0.059426<br>Output $0.02386 | Astra<br>$0.225016<br>Output $0.09808 | **$0.4991165** | $0.243131<br>12,052 tokens | 24/24 | $0.4991165 |

## Anthropic with caching

| Plan | Implement | Review 1 | Review 2 | Review 3 | Total USD | Output USD | Tests | Full input price |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| Opus<br>$0.09696<br>Output $0.06984 | Haiku<br>$0.01115724<br>Output $0.0060485 | Sonnet<br>$0.1012491<br>Output $0.02788 | — | — | **$0.20936634** | $0.1037685<br>18,377 tokens | 24/24 | $0.2118162 |
| Opus<br>$0.09696<br>Output $0.06984 | Haiku<br>$0.01115724<br>Output $0.0060485 | Opus<br>$0.1600318<br>Output $0.0454 | — | — | **$0.26814904** | $0.1212885<br>17,859 tokens | 24/24 | $0.3134402 |
| Opus<br>$0.09696<br>Output $0.06984 | Opus<br>$0.236783<br>Output $0.10322 | — | — | — | **$0.333743** | $0.17306<br>8,653 tokens | 24/24 | $0.337716 |
| Opus<br>$0.09696<br>Output $0.06984 | Sonnet<br>$0.1106395<br>Output $0.05414 | Opus<br>$0.1279908<br>Output $0.03556 | — | — | **$0.3355903** | $0.15954<br>10,684 tokens | 24/24 | $0.369544 |
| Opus<br>$0.09696<br>Output $0.06984 | Haiku<br>$0.01115724<br>Output $0.0060485 | Sonnet<br>$0.1012491<br>Output $0.02788 | Opus<br>$0.1370822<br>Output $0.03654 | — | **$0.34644854** | $0.1403085<br>20,204 tokens | 24/24 | $0.3521082 |

## Anthropic without caching

| Plan | Implement | Review 1 | Review 2 | Review 3 | Total USD | Output USD | Tests | Full input price |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| Opus<br>$0.10662<br>Output $0.09306 | Haiku<br>$0.0154375<br>Output $0.007203 | Sonnet<br>$0.107768<br>Output $0.02298 | — | — | **$0.2298255** | $0.123243<br>21,357 tokens | 24/24 | $0.2298255 |
| Opus<br>$0.10662<br>Output $0.09306 | Haiku<br>$0.0154375<br>Output $0.007203 | Opus<br>$0.140592<br>Output $0.03768 | — | — | **$0.2626495** | $0.137943<br>20,943 tokens | 24/24 | $0.2626495 |
| Opus<br>$0.10662<br>Output $0.09306 | Haiku<br>$0.0154375<br>Output $0.007203 | Sonnet<br>$0.107768<br>Output $0.02298 | Opus<br>$0.132764<br>Output $0.0298 | — | **$0.3625895** | $0.153043<br>22,847 tokens | 24/24 | $0.3625895 |
| Opus<br>$0.10662<br>Output $0.09306 | Opus<br>$0.257544<br>Output $0.10376 | — | — | — | **$0.364164** | $0.19682<br>9,841 tokens | 24/24 | $0.364164 |
| Opus<br>$0.10662<br>Output $0.09306 | Sonnet<br>$0.145934<br>Output $0.04871 | Opus<br>$0.130908<br>Output $0.0311 | — | — | **$0.383462** | $0.17287<br>11,079 tokens | 24/24 | $0.383462 |

## Google

| Plan | Implement | Review 1 | Review 2 | Review 3 | Total USD | Output USD | Tests | Full input price |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| Carbon<br>$0.180088<br>Output $0.1028 | Helium<br>$0.0922095<br>Output $0.0572025 | — | — | — | **$0.2722975** | $0.1600025<br>12,767 tokens | 24/24 | $0.2722975 |
| Carbon<br>$0.180088<br>Output $0.1028 | Hydrogen<br>$0.144325875<br>Output $0.0926775 | — | — | — | **$0.324413875** | $0.1954775<br>17,497 tokens | 24/24 | $0.358678 |
| Carbon<br>$0.180088<br>Output $0.1028 | Hydrogen<br>$0.144325875<br>Output $0.0926775 | Helium<br>$0.09150465<br>Output $0.042 | — | — | **$0.415918525** | $0.2374775<br>23,097 tokens | 24/24 | $0.4883185 |
| Carbon<br>$0.180088<br>Output $0.1028 | Neon<br>$0.332964<br>Output $0.26298 | — | — | — | **$0.513052** | $0.36578<br>22,672 tokens | 24/24 | $0.513052 |
| Carbon<br>$0.180088<br>Output $0.1028 | Helium<br>$0.0922095<br>Output $0.0572025 | Neon<br>$0.2569389<br>Output $0.14487 | — | — | **$0.5292364** | $0.3048725<br>22,425 tokens | 24/24 | $0.6060325 |
| Carbon<br>$0.180088<br>Output $0.1028 | Hydrogen<br>$0.144325875<br>Output $0.0926775 | Neon<br>$0.2376456<br>Output $0.12861 | — | — | **$0.562059475** | $0.3240875<br>26,071 tokens | 24/24 | $0.672601 |
| Carbon<br>$0.180088<br>Output $0.1028 | Hydrogen<br>$0.144325875<br>Output $0.0926775 | Helium<br>$0.09150465<br>Output $0.042 | Neon<br>$0.233907<br>Output $0.1536 | — | **$0.649825525** | $0.3910775<br>33,337 tokens | 24/24 | $0.7222255 |
| Carbon<br>$0.180088<br>Output $0.1028 | Carbon<br>$0.527868<br>Output $0.43454 | — | — | — | **$0.707956** | $0.53734<br>26,867 tokens | 24/24 | $0.707956 |
| Carbon<br>$0.180088<br>Output $0.1028 | Hydrogen<br>$0.144325875<br>Output $0.0926775 | Carbon<br>$0.501608<br>Output $0.39454 | — | — | **$0.826021875** | $0.5900175<br>37,224 tokens | 24/24 | $0.860286 |
| Carbon<br>$0.180088<br>Output $0.1028 | Helium<br>$0.0922095<br>Output $0.0572025 | Carbon<br>$0.579912<br>Output $0.47216 | — | — | **$0.8522095** | $0.6321625<br>36,375 tokens | 24/24 | $0.8522095 |
| Carbon<br>$0.180088<br>Output $0.1028 | Hydrogen<br>$0.144325875<br>Output $0.0926775 | Helium<br>$0.09150465<br>Output $0.042 | Carbon<br>$0.521164<br>Output $0.41408 | — | **$0.937082525** | $0.6515575<br>43,801 tokens | 24/24 | $1.0094825 |
| Carbon<br>$0.180088<br>Output $0.1028 | Helium<br>$0.0922095<br>Output $0.0572025 | Neon<br>$0.2569389<br>Output $0.14487 | Carbon<br>$0.530232<br>Output $0.42242 | — | **$1.0594684** | $0.7272925<br>43,546 tokens | 24/24 | $1.1362645 |
| Carbon<br>$0.180088<br>Output $0.1028 | Neon<br>$0.332964<br>Output $0.26298 | Carbon<br>$0.6378782<br>Output $0.58762 | — | — | **$1.1509302** | $0.9534<br>52,053 tokens | 24/24 | $1.208352 |
| Carbon<br>$0.180088<br>Output $0.1028 | Hydrogen<br>$0.144325875<br>Output $0.0926775 | Neon<br>$0.2376456<br>Output $0.12861 | Carbon<br>$0.601756<br>Output $0.49468 | — | **$1.163815475** | $0.8187675<br>50,805 tokens | 24/24 | $1.274357 |
| Carbon<br>$0.180088<br>Output $0.1028 | Hydrogen<br>$0.144325875<br>Output $0.0926775 | Helium<br>$0.09150465<br>Output $0.042 | Neon<br>$0.233907<br>Output $0.1536 | Carbon<br>$0.53482<br>Output $0.42774 | **$1.184645525** | $0.8188175<br>54,724 tokens | 24/24 | $1.2570455 |

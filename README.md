# Benilab Umbrel Store

Loja comunitária do Umbrel com os apps do homelab **Benilab**.

## Como adicionar ao Umbrel

**App Store › ⋯ › Community App Stores**, cole o endereço abaixo e clique em **Add**:

```
https://github.com/adalbertosj/benilab-umbrel-store
```

## Apps

| App | Para que serve |
|---|---|
| **OmniView** | CFTV inteligente: ao vivo, gravação contínua, linha do tempo, IA e reconhecimento facial |
| **OmniView Ponte** | Leva as câmeras de outro servidor (webcam USB ou câmera de notebook) para o OmniView |
| **EndoScope** | Captura de exames endoscópicos, pacientes e laudos em PDF — tudo no seu Umbrel |
| **EndoScope Ponte** | Leva a placa de captura de outro servidor (perto da torre de endoscopia) para o EndoScope |
| **Calivix (antigo)** | Versão até a 1.0.14, só das TVs. Desde a 2.0.0 as TVs ficam no app Calivix abaixo |
| **Orbe** | Acervo dos vídeos de procedimentos, com laudos, marcadores e busca — tudo no seu Umbrel |
| **Calivix** | Seus vídeos e o Ao vivo para a box do carro e os apps, mais o ajuste fino das TVs Android/Google TV e o controle remoto |
| **Feixe** | Controles por infravermelho (Broadlink) sem nuvem: ar-condicionado, ventilador, som, projetor… pelo celular, tablet e computador |

## Adicionar um app novo

Cada app é uma pasta `adalberto-<nome>/` com `umbrel-app.yml` (id `adalberto-<nome>`) e
`docker-compose.yml`. O id da loja (`adalberto`) é o prefixo obrigatório de todos os apps.

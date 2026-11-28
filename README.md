<div align="center">

# 🥁 Drum Pad Machine

**Uma bateria eletrônica de 9 pads tocada pelo teclado, feita em C++ com SFML.**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![SFML](https://img.shields.io/badge/SFML-2.x-8CC445?logo=sfml&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)
![Ano](https://img.shields.io/badge/2021-projeto_de_estudo-lightgrey)

<img src="docs/media/drum_pad.gif" width="380" alt="Drum Pad Machine em uso">

🔊 **[Ver a demonstração com som](https://github.com/felipnunes/Drum_pad_machine/raw/main/docs/media/drum_pad_demo.mp4)**

<sub>Reprodução da tela do programa, montada com as imagens e os sons do próprio projeto.</sub>

</div>

---

## 🎵 Sobre

O Drum Pad Machine transforma o teclado numa **bateria eletrônica**. Cada tecla dispara um som e acende o pad correspondente na tela, e dá para trocar de kit em tempo real para mudar todos os sons de uma vez.

## ✨ Funcionalidades

- **9 pads** numa grade 3 × 3, cada um ligado a uma tecla.
- **Feedback visual**: o pad muda de cor enquanto a tecla está pressionada.
- **Troca de kit** com as teclas `1`, `2` e `3`. O número do kit ativo fica destacado em vermelho.
- **2 kits de sons**:
  - **Kit 1**: kick, snare, clap, hi-hat, open hi-hat e três toms.
  - **Kit 2**: kick, snare, hi-hat, três notas solo e três notas de "zebrallete".
- **Um disparo por toque**: segurar a tecla não repete o som. Para tocar de novo, é preciso soltar e apertar outra vez, como num pad de verdade.
- **Vários sons ao mesmo tempo**: cada pad tem seu próprio canal de áudio, então dá para tocar várias teclas juntas.

## 🎹 Controles

O layout das teclas segue o desenho dos pads na tela:

<div align="center">

| | | |
|:---:|:---:|:---:|
| `R` | `T` | `Y` |
| `F` | `G` | `H` |
| `V` | `B` | `N` |

</div>

| Tecla | Ação |
|---|---|
| `1` `2` `3` | Troca o kit de sons |
| `Esc` | Sair |

**Sons do kit 1:**

| | | |
|:---:|:---:|:---:|
| `R` tom 3 | `T` snare | `Y` open hi-hat 2 |
| `F` open hi-hat | `G` tom 1 | `H` tom 2 |
| `V` kick | `B` hi-hat | `N` clap |

## ⚙️ Como funciona

- **`display.h`** monta a grade de *sprites* dos pads e os ícones dos kits, e troca a cor do pad pressionado e do kit ativo.
- **`sound.h`** carrega todos os samples na inicialização numa matriz `[som][kit]` de `sf::SoundBuffer`. Trocar de kit só reaponta os 9 `sf::Sound` ativos para os buffers do outro kit, sem recarregar nenhum arquivo.
- Um vetor `is_pressed[9]` guarda o estado de cada tecla. O som só toca na **transição** de solto para pressionado, o que evita disparos repetidos enquanto a tecla fica segurada.

## 🚀 Como rodar

Você precisa de um compilador C++ e da **SFML 2.x**.

```bash
git clone https://github.com/felipnunes/Drum_pad_machine.git
cd Drum_pad_machine
g++ -c main.cpp && g++ main.o -o sfml-app -lsfml-graphics -lsfml-window -lsfml-system -lsfml-audio
./sfml-app
```

> Rode o programa de dentro da pasta do projeto: imagens e sons são carregados de `assets/` por caminho relativo.
>
> **Windows:** o projeto foi feito com MinGW. As DLLs da SFML já estão na raiz do repositório. Também são necessárias as DLLs do MinGW (`libgcc_s_dw2-1.dll` e `libstdc++-6.dll`), que vêm junto com o compilador.

## 🗂️ Estrutura

```
Drum_pad_machine/
├── main.cpp          # janela e loop principal
├── display.h         # pads, ícones dos kits e cores
├── sound.h           # samples, kits e mapeamento das teclas
└── assets/
    ├── images/       # pads e ícones 1, 2, 3
    └── audios/
        ├── sample1/  # kit 1
        └── sample2/  # kit 2
```

## 👤 Autor

**Felipe Carvalho**

[LinkedIn](https://linkedin.com/in/)

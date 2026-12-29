# ETWR List

Voos que vão entrar no teu setor.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/ETWR-List/releases/latest) · [Manual em PDF](manual/ETWR-List-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/ETWR-List/total?label=downloads)

![ETWR List](images/etwr-list.png)

## Instalar e usar, em resumo

1. Descarrega [`ETWR-List-Quick.exe`](https://github.com/pmlgdfp/ETWR-List/releases/latest/download/ETWR-List-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRETWR` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

A **ETWR List** junta os voos que vão entrar no teu setor, com a hora e o nível a que entram.

### Para que serve

- Saber quantos voos vêm aí.
- Preparar a sequência antes de chamarem.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/ETWR-List/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`ETWR-List-Quick.exe`](https://github.com/pmlgdfp/ETWR-List/releases/latest/download/ETWR-List-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`ETWR-List-Setup.exe`](https://github.com/pmlgdfp/ETWR-List/releases/latest/download/ETWR-List-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`ETWR-List.zip`](https://github.com/pmlgdfp/ETWR-List/releases/latest/download/ETWR-List.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`ETWR-List.dll`](https://github.com/pmlgdfp/ETWR-List/releases/latest/download/ETWR-List.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **ETWR-List-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **ETWR List** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **ETWR-List-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **ETWR-List-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **ETWR-List.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **ETWR-List.dll**.
3. Clica em **ETWR List** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **ETWR-List-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **ETWR-List-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **ETWR List**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### A ETWR List

![A ETWR List](images/etwr-list-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Barra de título: arrasta-a para mudar a janela de sítio. O quadrado da direita fecha. |
| **2** | **LOAD** e o número de voos que vão entrar. Clica para ver só esses. |
| **3** | Cabeçalho das colunas. |
| **4** | Um voo por linha. As cores estão na tabela. |

### As colunas

| Nome | Significado |
|---|---|
| **C/S** | Indicativo. |
| **ETN** | Hora prevista de entrada. |
| **PEL** | Nível planeado de entrada, com o triângulo a dizer por onde entra. |
| **SID / DRWY** | Saída (ou **RWY HDG**) e pista. |
| **ATYP** | Tipo de avião. |
| **RFL** | Nível pedido. |
| **ASSR** | Squawk atribuído. |
| **ADEP / ADES** | Origem e destino. |

### As cores

| Cor | Significado |
|---|---|
| Branco | O voo é teu. |
| Verde claro | Está coordenado contigo. |
| Verde escuro | Está só avisado. |
| STAR e pista a verde vivo | Ainda ninguém as deu. |

## Passo a passo

### Abrir e fechar

1. Escreve `.LFRETWR` e carrega em <kbd>Enter</kbd>. A lista aparece.
2. Arrasta a barra de título para o sítio onde a queres.
3. Da próxima vez abre no mesmo sítio, aberta ou fechada como a deixaste.

### Mexer na lista

1. **View** escolhe se o cabeçalho aparece e que colunas se veem. **Default** volta ao início.
2. **Font** muda o tamanho da letra: **Small**, **Medium** ou **Large**.
3. A palavra a seguir é a ordem. Clica nela para escolher outra.
4. **Reduced** mostra a lista curta.
5. Uma palavra a azul quer dizer que o filtro ou a ordem não é o normal.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRETWR` | Abre ou fecha a lista. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/ETWR-List/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh ETWR-List
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.

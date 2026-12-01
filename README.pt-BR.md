<div align="center">

# Flöde

**Uma biblioteca de apps e gerenciador de arquivos rápido, feito para controle e toque, para PlayStation 4**

Navegue pelos pacotes dos seus próprios servidores, instale e organize seus apps, gerencie discos USB, teste sua rede e use tudo
pelo console, por um celular ou por um computador.

[![Última versão](https://img.shields.io/github/v/release/psflode/flode?label=vers%C3%A3o&color=41cdf0)](https://github.com/psflode/flode/releases/latest)
![Plataforma](https://img.shields.io/badge/plataforma-PlayStation%204-1f6feb)
![Idiomas](https://img.shields.io/badge/idiomas-7-3fb950)

[English](README.md) · **Português (Brasil)**

<img src="docs/screenshots/01-repositories.png" alt="Flöde: a aba Repositórios com uma grade de apps" width="860">

</div>

---

## Conteúdo

1. [Aviso importante](#aviso-importante)
2. [Destaques](#destaques)
3. [Telas](#telas)
4. [Recursos em detalhe](#recursos-em-detalhe)
5. [Requisitos](#requisitos)
6. [Instalação](#instalação)
7. [Primeiros passos](#primeiros-passos)
8. [Controles](#controles)
9. [Ferramentas de rede](#ferramentas-de-rede)
10. [Interface web e páginas do celular](#interface-web-e-páginas-do-celular)
11. [Privacidade](#privacidade)
12. [Como funciona](#como-funciona)
13. [Compilando a partir do código](#compilando-a-partir-do-código)
14. [Limitações conhecidas](#limitações-conhecidas)
15. [Componentes de terceiros](#componentes-de-terceiros)
16. [Licença](#licença)

---

## Aviso importante

- **O Flöde não contém, não hospeda, não distribui e não indica nenhum app nem outro conteúdo protegido por direitos autorais.** Ele é só um
  gerenciador: você diz onde estão os *seus próprios* arquivos (um NAS, um computador, um servidor FTP, um disco USB) e ele os organiza.
- Use-o **somente com conteúdo que você possui ou tem o direito de usar.**
- O Flöde é feito para um console que o **proprietário** preparou para executar apps adicionais. Este repositório não traz instruções
  nem ferramentas para preparar um console.
- "PlayStation" e "PS4" são marcas registradas da Sony Interactive Entertainment Inc. O Flöde é um projeto independente e **não tem
  afiliação, patrocínio nem aprovação** da Sony. Os demais nomes pertencem aos seus donos e são usados só para dizer com o que o programa funciona.
- O software é fornecido **no estado em que se encontra**, sem garantia de qualquer tipo. Mantenha suas próprias cópias do que for importante.

## Destaques

- **Repositórios:** liste os pacotes de servidores que você mantém (**HTTP**, **Samba** ou **FTP**) com capa, quantidade e tamanho, e baixe
  em várias conexões ao mesmo tempo.
- **Instalação em um passo:** os pacotes baixados vão para o instalador do sistema na ordem certa (base, atualização, complementos).
- **Biblioteca:** tudo o que está instalado, agrupado por app com sua atualização e complementos, no armazenamento interno e no estendido.
- **Armazenamento e USB:** espaço de cada disco, cópia de apps para um disco USB ou uma pasta de rede, mover entre discos, formatar e ejetar.
- **Aba Rede:** um mapa ao vivo do tráfego, um cliente de VPN embutido, um **teste de velocidade** e um **teste de rede** que diz, em palavras simples,
  onde está um problema de conexão.
- **Controle de qualquer lugar:** interface web e páginas de celular por QR code.
- **Feito para o sofá:** controle, touch pad, teclado na tela, temas e sons; **7 idiomas**.

## Telas

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/02-library.png" alt="Aba Biblioteca com apps instalados, dois deles marcados"><br><sub><b>Biblioteca</b> - apps instalados com seus pacotes e tamanhos.</sub></td>
    <td width="50%"><img src="docs/screenshots/03-transfers.png" alt="Aba Transferências com downloads, um envio e uma instalação em andamento"><br><sub><b>Transferências</b> - downloads, envios e instalações, cada um com sua barra e velocidade.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/04-storage.png" alt="Aba Armazenamento com o disco interno, dois discos USB e o armazenamento estendido"><br><sub><b>Armazenamento</b> - espaço de cada disco e o que há nele.</sub></td>
    <td width="50%"><img src="docs/screenshots/07-settings.png" alt="Aba Configurações"><br><sub><b>Configurações</b> - idioma, tema, transferências, interface web e mais.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/05-network-test.png" alt="Relatório do teste de rede com cinco blocos verdes: PS4, roteador, modem e provedor, DNS, sites seguros"><br><sub><b>Teste de rede</b> - descobre onde a conexão para.</sub></td>
    <td width="50%"><img src="docs/screenshots/06-speed-test.png" alt="Teste de velocidade com cartões de latência, download e upload e gráficos ao vivo"><br><sub><b>Teste de velocidade</b> - latência, download e upload com gráficos ao vivo.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/08-help.png" alt="Aba Ajuda com perguntas e respostas por assunto"><br><sub><b>Ajuda</b> - perguntas e respostas dentro do programa.</sub></td>
  </tr>
</table>

> As telas acima são ilustrações feitas com nomes de apps fictícios. Elas mostram o layout, as cores e os textos reais do programa (em inglês).

## Recursos em detalhe

### Repositórios e downloads
- Adicione servidores do tipo **HTTP** (listagem de pasta ou um `catalog.json`), **Samba (SMB1)** ou **FTP**; teste, ative, edite, clone, reordene e remova.
- A **visão unida** agrupa o mesmo app encontrado em vários servidores e pode trocar sozinha para o link mais rápido.
- Os downloads podem ser divididos em **várias conexões** (tamanho do bloco e número de conexões ajustáveis), pausados, retomados e repetidos.
- O modo *Apenas atualizar* baixa e instala só o que falta.

### Biblioteca, armazenamento e cópias
- Apps instalados agrupados com suas atualizações e complementos; iniciar, desinstalar (tudo, só a atualização ou só os complementos) e ver os arquivos.
- **Copie** um app instalado para um disco USB ou uma pasta Samba/FTP, sempre com as mesmas duas perguntas: copiar tudo ou só o que falta, e depois para onde.
- Reinstale a partir de uma cópia, mova ou copie entre discos USB, renomeie pastas e arquivos pelo cabeçalho do pacote.
- **Dados salvos:** liste, copie, restaure e clone.
- **Explorer:** gerenciador de arquivos com copiar, recortar, colar, renomear e apagar, e uma chave de escrita que protege as áreas do sistema.
- **Aba Armazenamento:** espaço por disco, discos USB numerados, formatar e ejetar.

### Contas e tela inicial
- Veja os usuários locais do console com suas imagens, renomeie-os e escolha uma nova imagem de um banco, da internet, de arquivos ou do celular (com ferramenta de corte).
- Organize a ordem dos ícones da tela inicial.

### Rede
- **Aba Rede:** um desenho ao vivo da topologia (PS4, roteador, modem, provedor, VPN, NAS e internet) com a taxa real de dados em cada ligação.
- **VPN:** um cliente embutido baseado em WireGuard (NordVPN ou Proton VPN) com reconexão automática depois de uma queda de internet.
- **Teste de velocidade**, **teste de rede** e um **Log** que explica cada falha. Veja [Ferramentas de rede](#ferramentas-de-rede).

### Estatísticas e ferramentas
- **Estatísticas** ao vivo do console e do programa: CPU, memória, temperaturas, rede e discos.
- Uma aba **Log** com uma frase simples para cada evento, pintada de verde, amarelo ou vermelho.
- Comandos para reiniciar o programa, atualizar a tela inicial e mais.

### Conforto
- Sete idiomas: inglês, português (Brasil), francês, espanhol, alemão, russo e japonês.
- Temas, sons, suporte a toque, uma trava numérica opcional e uma aba **Ajuda** com perguntas e respostas.
- O programa se atualiza pelas versões deste repositório e sempre pergunta antes de instalar algo.

## Requisitos

- Um console PlayStation 4 preparado pelo proprietário para executar apps adicionais. O Flöde foi desenvolvido e testado em um console e firmware; os outros não foram testados.
- Uma rede local. Para repositórios: um servidor **HTTP**, **Samba (SMB1)** ou **FTP**. Use **endereços IP**, não nomes.
- Opcional: um disco USB formatado em **exFAT** para as cópias (o FAT32 não guarda arquivos acima de 4 GB).
- Opcional: uma conta NordVPN ou Proton VPN, só se você quiser a VPN embutida.

## Instalação

1. Baixe o pacote da versão mais recente na página de [**Releases**](https://github.com/psflode/flode/releases/latest).
2. Instale com o método que você costuma usar para seus próprios apps.
3. Abra o **Flöde**. Na primeira vez ele mostra uma tela de carregamento enquanto prepara o agente e lê seus repositórios, discos e rede.

Identificadores: Title ID `FLDE00001`, Content ID `IV0000-FLDE00001_00-FLODE00000000001`.

## Primeiros passos

1. **Adicione um repositório:** *Configurações > Repositórios > Adicionar*. Escolha o tipo e digite um endereço como `smb://192.168.1.10/pasta` ou `ftp://192.168.1.20/pkg`.
2. Abra **Repositórios**, escolha um item e baixe. Acompanhe em **Transferências**.
3. Com a *instalação automática* ligada, cada pacote é instalado assim que chega.
4. Para guardar cópias do que instalou: em **Armazenamento**, escolha um disco USB para cópias; depois, em **Biblioteca**, segure Quadrado sobre um app.

## Controles

| Botão | Ação |
|---|---|
| **X** | Abrir / confirmar |
| **Círculo** | Voltar / cancelar |
| **Quadrado** | Ação principal da tela (toque rápido) e copiar / mais (segurar) |
| **Triângulo** | Ação secundária da tela |
| **L1 / R1** | Aba anterior / próxima |
| **L2 / R2** | Página anterior / próxima |
| **OPTIONS** | Menu da tela |
| **Touch pad** | Busca e navegação por toque |

Os botões úteis de cada tela aparecem sempre no rodapé.

## Ferramentas de rede

Abra a aba **Rede**. O **Triângulo** faz o *Teste de rede*, o **Círculo** abre o *Teste de velocidade* e o **OPTIONS** tem os dois, além das cores do tráfego, dos componentes da topologia e do glossário.

### Teste de rede
Ele percorre o caminho do console até a internet, camada por camada, e termina com um relatório que qualquer pessoa entende:

| Passo | Pergunta |
|---|---|
| 1 | O PS4 recebeu uma rede (IP, roteador, DNS)? |
| 2 | O roteador responde? |
| 3 | A internet responde por número? |
| 4 | O DNS funciona? (perguntado direto aos seus servidores DNS) |
| 5 | Os nomes dos sites são encontrados? |
| 6 | A conexão segura (HTTPS) abre? |
| 7 | O programa consegue baixar de verdade? |
| 8 | A data e a hora do console estão certas? |
| 9 | Qual a velocidade de um download rápido? |
| 10 | Se a VPN estiver ligada: o túnel leva a conexão? |

Cinco blocos (**PS4 > Roteador > Modem / provedor > DNS > Sites seguros**) ficam verdes, amarelos ou vermelhos, e o primeiro vermelho é **onde o sinal para**.
Embaixo, um veredito em linguagem simples diz o que fazer: reiniciar o modem, trocar o DNS, acertar o relógio, desligar um filtro... O mesmo relatório vai para o Log.
O teste sempre termina: ele para sozinho em no máximo 75 segundos.

### Teste de velocidade
Latência, jitter, download e upload pelo mesmo caminho que o programa usa para o próprio tráfego (pela VPN quando ela está ligada), com gráficos ao vivo, o servidor e o centro de dados usados e o tempo que levaria para baixar 1, 10 e 50 GB. Pode rodar por tamanho, por tempo ou no padrão do programa. Quando falha, o Log diz o motivo e faz a mesma investigação camada por camada.

## Interface web e páginas do celular

Ligue *Configurações > Servidor web* e abra o endereço mostrado ali em qualquer aparelho da sua rede. A página segue o idioma do console. As páginas do celular (abertas por QR code) só existem enquanto a tela do QR está aberta e usam um endereço aleatório.

Não exponha a interface web na internet.

## Privacidade

- Configurações, repositórios e credenciais que você digita ficam guardados **no console**. Não existe conta em nenhum servidor do projeto, e as senhas nunca aparecem na página web.
- **Dados anônimos de uso (ligados por padrão; desligue em *Configurações > Versão > Enviar dados anônimos*):** ao abrir, o programa envia uma pequena mensagem com um ID aleatório criado na primeira execução (não é número de série nem conta), o número da versão, o idioma e o número do firmware. Ele não envia o endereço IP, o país nem a cidade: o servidor descobre o país e a cidade aproximada pela própria conexão e não guarda o IP. Servem só para saber onde o programa é usado e melhorar os idiomas. Com a opção desligada, nada é enviado.
- O programa consulta a última versão deste repositório para ver se existe uma mais nova e pergunta antes de baixar ou instalar qualquer coisa.
- Fora isso, ele só fala com o que você configura: seus repositórios e aparelhos e, se você ligar, o provedor de VPN e o download opcional de imagens.

## Como funciona

O aplicativo roda numa área restrita que só enxerga `/data`. Para listar os apps instalados, usar os discos USB e chamar o instalador, ele depende de um pequeno programa auxiliar, o **agente**, que roda no console com mais permissões e responde a pedidos HTTP no próprio console.

```
+-------------------------------+      HTTP (só no console)      +------------------------------+
|  Flöde (aplicativo, C++)      | -----------------------------> |  Agente (C)                  |
|  interface SDL2, downloads,   |                                |  apps instalados, instalador,|
|  repositórios, VPN, página web| <----------------------------- |  discos USB, ações do sistema|
+---------------+---------------+                                +------------------------------+
                | HTTP / Samba (SMB1) / FTP
                v
      seu NAS, computador ou servidor
```

O aplicativo inicia o agente sozinho quando precisa. A interface é desenhada com SDL2; as telas, a página web e as páginas do celular usam as mesmas traduções.

## Compilando a partir do código

O Windows é o computador de compilação suportado.

1. Instale o **OpenOrbis PS4 toolchain**, o **LLVM/clang 18** e um runtime **.NET**.
2. Rode `build_check.ps1`. Ele compila cada arquivo-fonte, confere que nada antigo foi ligado, varre o pacote atrás de dados pessoais (endereços, tokens, e-mails), monta o pacote e o valida.
3. O agente tem seu próprio script de compilação.

As ilustrações deste README são geradas por `tools/make-readme-screens.py` (precisa de `pip install pillow`).

## Limitações conhecidas

- O suporte a SMB é **somente SMB1**; servidores modernos precisam permiti-lo.
- Algumas ações dependem do agente e do sistema do console; um agente antigo mostra uma mensagem clara em vez de falhar.
- As ações de energia são pedidos ao sistema do console e podem se comportar de outro jeito em outros firmwares.

## Componentes de terceiros

O Flöde é construído com estes projetos e agradece a eles. Cada um mantém sua licença; leia-as nos repositórios deles.

- OpenOrbis PS4 Toolchain
- SDL2 (libsdl-org)
- libwebp (Google)
- bibliotecas stb (Sean Barrett)
- SQLite
- Noto Sans (Google), sob a SIL Open Font License
- O protocolo WireGuard (WireGuard é marca registrada de Jason A. Donenfeld)
- LLVM / clang

## Licença

Veja o arquivo `LICENSE` na raiz do repositório. Os componentes de terceiros mantêm suas próprias licenças.

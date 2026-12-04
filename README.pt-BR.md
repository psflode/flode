<div align="center">

Sua busca por um gerenciador de arquivos perfeito para o seu PS4 termina aqui.
Bem-vindo ao FLÖDE.

<img src="image/flode-intro.gif" alt="Flöde" width="520" height="520">

[English](README.md) · **Português (Brasil)**

</div>

---

# Flöde

**Um gerenciador de arquivos rápido para o PlayStation 4, feito para usar do sofá com o controle, o touchpad, o celular ou o computador.**

O Flöde encontra seus arquivos na sua própria rede (um NAS, um computador, um servidor de arquivos), leva-os até o console, instala,
copia entre discos, mantém tudo organizado e explica, em palavras simples, o que está acontecendo e por quê quando algo dá errado.
Ele também gerencia os discos USB ligados ao console, mostra como está a sua rede e pode ser usado de qualquer navegador.

Se você nunca ouviu falar em "gerenciador de arquivos", pense nele como o **Explorer do seu PS4**, com muito mais coisas embutidas.

---

## Sumário

1. [Aviso legal](#aviso-legal)
2. [O que é o Flöde, em palavras simples?](#o-que-é-o-flöde-em-palavras-simples)
3. [O que eu posso fazer com ele?](#o-que-eu-posso-fazer-com-ele)
4. [As abas, uma a uma](#as-abas-uma-a-uma)
5. [Usando sem o controle](#usando-sem-o-controle)
6. [Idiomas, temas e conforto](#idiomas-temas-e-conforto)
7. [Segurança: o que o Flöde nunca faz sozinho](#segurança-o-que-o-flöde-nunca-faz-sozinho)
8. [Privacidade](#privacidade)
9. [Requisitos](#requisitos)
10. [Instalação](#instalação)
11. [Começando em cinco passos](#começando-em-cinco-passos)
12. [Controles](#controles)
13. [Ferramentas de rede](#ferramentas-de-rede)
14. [Como funciona](#como-funciona)
15. [Limitações conhecidas](#limitações-conhecidas)
16. [Componentes de terceiros](#componentes-de-terceiros)
17. [Licença](#licença)

---

## Aviso legal

- **O Flöde não contém, não hospeda, não distribui nem aponta para arquivos, aplicativos ou qualquer outro conteúdo protegido por direitos autorais.**
  Ele é apenas um gerenciador: você diz onde estão os *seus próprios* arquivos (um NAS, um computador, um servidor FTP, um disco USB) e ele os
  organiza. Ele também não traz nenhum endereço pronto.
- Use-o **somente com arquivos que são seus ou que você tem o direito de usar.**
- Este repositório **não dá instruções nem oferece ferramentas** para preparar, alterar ou desbloquear um console.
- "PlayStation" e "PS4" são marcas da Sony Interactive Entertainment Inc. O Flöde é um projeto independente e **não é afiliado, patrocinado
  nem endossado** pela Sony. Os demais nomes pertencem aos seus donos e são usados apenas para dizer com o que o programa trabalha.
- O software é fornecido **como está**, sem garantia de qualquer tipo. Guarde as suas próprias cópias de tudo o que for importante.

## O que é o Flöde, em palavras simples?

O Flöde é um aplicativo que roda no PS4 e tem uma única função: **cuidar de arquivos**.

- Seus arquivos normalmente ficam em outro lugar: num NAS, num computador, num servidor da sua casa. O Flöde **lê esses lugares** e mostra o
  que há neles, com imagens, nomes e tamanhos, como um catálogo.
- Quando você escolhe algo, o Flöde **baixa**, o mais rápido que a sua rede permitir, e **entrega ao instalador do próprio console**.
- Tudo o que já está no console, no disco interno, no armazenamento estendido ou em discos USB, é **listado, contado e organizado** num só
  lugar, para você sempre saber o que está onde e quanto espaço resta.
- Quando você quer **liberar espaço ou guardar uma cópia**, o Flöde copia ou move arquivos para um disco USB ou para uma pasta de rede,
  confere se a cópia ficou boa e só depois deixa você remover o original.
- Em volta disso, ele traz as ferramentas que um gerenciador de arquivos deve ter: um **navegador de arquivos** de verdade, **contas**, um
  **teste de rede**, um **teste de velocidade**, um **cliente de VPN**, **estatísticas** ao vivo e uma **Ajuda** com perguntas e respostas
  dentro do programa.

Tudo foi pensado para ser lido de relance numa TV: texto grande, cores claras, uma barra para cada coisa em andamento e um rodapé que sempre
mostra qual botão faz o quê.

## O que eu posso fazer com ele?

| Eu quero... | O Flöde faz isso... |
|---|---|
| Ver o que há nos meus servidores | Adicionando **repositórios** (HTTP, Samba ou FTP). Cada um é lido e mostrado em grade, com capa, nome, tamanho e tipo. |
| Baixar e instalar rápido | Baixando em **várias conexões ao mesmo tempo**, na ordem certa (base, atualização, complementos), e instalando sozinho se você quiser. |
| Baixar só o que falta | O modo **Apenas Atualizar** compara o que você tem com o que o servidor oferece. |
| Evitar duplicatas de vários servidores | A **visão Unidos** agrupa o mesmo item encontrado em vários servidores e pode trocar sozinha para o link mais rápido. |
| Saber exatamente o que está instalado | A **Biblioteca** lista tudo o que está instalado, agrupado com suas atualizações e complementos, no armazenamento interno e no estendido. |
| Liberar espaço no console | **Mover uma instalação para um disco USB**: os arquivos são copiados, conferidos e trocados por links, e o console continua abrindo tudo como antes enquanto aquele disco estiver conectado. Dá para desfazer com uma escolha. |
| Guardar uma cópia | **Backups** em discos USB ou numa pasta de rede (Samba ou FTP), com nomes de pasta ordenados e uma lista clara do que cada um contém. |
| Trazer uma cópia de volta | **Reinstalar a partir de um backup**, ou mover e copiar backups entre discos USB. |
| Ver o espaço de cada disco | A aba **Armazenamento**: total, ocupado e livre de cada disco, USBs numerados de 0 a 7, formatar e ejetar. |
| Navegar, copiar, recortar, colar, renomear e apagar arquivos | O **Explorer**, com um interruptor de escrita que protege as áreas do sistema por padrão. |
| Gerenciar os usuários do console | A aba **Contas**: ver, renomear, criar, remover e trocar as imagens (de um banco de imagens, da internet, de arquivos ou do celular, com ferramenta de recorte). |
| Arrumar a tela inicial | **Organizar Tela Inicial** coloca tudo em pastas, em ordem alfabética, e recarrega a tela. |
| Descobrir por que a internet está lenta | O **Teste de rede** percorre todo o caminho e diz onde a conexão para; o **Teste de velocidade** mede latência, download e upload. |
| Proteger o meu tráfego | O **cliente de VPN** embutido, com reconexão automática após uma queda. |
| Acompanhar o console | **Estatísticas** ao vivo: processador, memória, temperaturas, rede e discos. |
| Usar pelo celular ou computador | A **interface web** e as páginas de celular abertas por QR code. |
| Entender cada falha | O **Log** escreve uma frase simples para cada evento, em verde, amarelo ou vermelho, com o motivo quando algo falha. |

## As abas, uma a uma

O Flöde é organizado em abas, como um navegador. **L1** e **R1** alternam entre elas. Algumas abas só aparecem quando têm o que mostrar (por
exemplo, *Backups* precisa de um disco USB escolhido para backup). Você pode mostrar, ocultar e reordenar as abas em *Configurações*.

### Repositórios
Seus servidores, lidos e mostrados em grade. Cada repositório pode ser **HTTP** (listagem de pasta ou um `catalog.json`), **Samba** ou **FTP**.
Dá para testar, ativar, editar, clonar, reordenar e remover. Os itens têm capas, etiquetas do tipo de conteúdo e da geração do console, e informações
de tamanho e de quantas partes cada um tem. Pesquisar, ordenar e filtrar estão sempre à mão.
A **visão Unidos** junta o mesmo item de vários servidores numa só entrada, lê o cabeçalho do pacote para ter certeza de que é a mesma coisa e
pode trocar para o link mais rápido automaticamente.

### Transferências
Tudo o que está em movimento: downloads, envios, cópias e instalações, cada um com sua barra, velocidade e tempo restante. Você pode **pausar, retomar,
tentar de novo e cancelar**, abrir uma janela de detalhes de qualquer transferência e limpar as concluídas à mão ou automaticamente. Os downloads
podem ser divididos em **várias conexões**, e você escolhe como é feita a cópia para um disco USB (em fila para HDs, em paralelo para SSDs).
Opcionalmente, um download concluído é instalado sozinho.

### Biblioteca
Tudo o que está instalado no console, agrupado com suas atualizações e complementos. Daqui você pode abrir um item, ver seus arquivos e tamanhos,
**desinstalar** (tudo, só a atualização ou só os complementos), **fazer backup** e **mover uma instalação para um disco USB** (e trazer de volta). Itens
movidos para um disco USB ganham uma etiqueta verde com o número do disco, e o botão de filtro (R3) permite ver só os de um disco.

### Backups
O que você guardou nos seus discos USB (ou pastas de rede): navegar, renomear pastas pelo cabeçalho do pacote, reinstalar, copiar ou mover entre
discos, proteger com cadeado e apagar. Um filtro mostra só o que cabe no espaço que você tem.

### Armazenamento
Um cartão por disco: o disco interno, o armazenamento estendido e cada disco USB, com uma barra e os números de total, ocupado e livre. Escolha
quais discos USB servem para backup, defina a numeração dos discos (0 a 7), **formate** e **ejete com segurança** um disco.

### Explorer
Um gerenciador de arquivos de dois painéis para o console e seus discos USB: copiar, recortar, colar, renomear, criar pastas e apagar. A escrita no
armazenamento interno e no estendido fica **desligada até você liberar**, para proteger o sistema.

### Contas
Os usuários locais do console com suas imagens. Ative ou desative contas, crie, renomeie e remova, e troque a imagem a partir de um banco de imagens,
da internet, de um arquivo ou do celular.

### Tela inicial
Mostra e muda a ordem dos ícones da tela inicial do console e pode organizá-los em pastas, em ordem alfabética.

### Rede
Um **desenho ao vivo da sua rede**: PS4, roteador, modem, provedor, VPN, NAS e internet, com a taxa de dados real em cada ligação. Daqui você chega ao
**Teste de rede**, ao **Teste de velocidade**, à **VPN** e a um glossário dos termos. Veja [Ferramentas de rede](#ferramentas-de-rede).

### Estatísticas
O console e o programa em tempo real: processador, memória, temperaturas, rede e discos, com pequenos gráficos.

### Comandos
Reiniciar, colocar em repouso ou desligar o console, e organizar e recarregar a tela inicial, sempre perguntando antes de agir.

### Configurações
Tudo é explicado ali mesmo: idioma, tema, sons, teclado, as abas que você quer, repositórios e sua ordem, comportamento de download e instalação, a
ordem das cópias para o USB, o servidor web, um cadeado numérico, atualizações e mais.

### Log
Um histórico em linguagem simples do que o Flöde fez: *"início do download de..."*, *"fim da cópia de..."*, *"falha na cópia de... Motivo: ..."*.
Verde é sucesso, amarelo é atenção, vermelho é falha.

### Ajuda e Sobre
Uma **Ajuda** embutida com perguntas e respostas por assunto, com pesquisa e ilustrações desenhadas como as telas reais, e uma aba **Sobre** com a
versão e os créditos.

## Usando sem o controle

- **Toque:** as telas respondem ao toque no touchpad do console. Toque para selecionar, arraste para rolar.
- **Interface web:** ative *Configurações > Servidor web* e abra o endereço mostrado ali em qualquer aparelho da sua rede. A página segue o idioma do
  console. Não exponha à internet.
- **Páginas de celular:** algumas ações mostram um QR code; leia com o celular e termine nele (digitar um endereço longo, escolher uma imagem).
  Essas páginas existem só enquanto a tela do QR estiver aberta e usam um endereço aleatório.
- **Teclado:** o Flöde tem teclado próprio na tela e também pode usar o do sistema.

## Idiomas, temas e conforto

- **Sete idiomas:** inglês, português (Brasil), francês, espanhol, alemão, russo e japonês.
- Temas, sons ao mover o cursor, escolha da primeira aba a abrir e de quais abas mostrar.
- Um **cadeado numérico** opcional para o programa.
- Uma **tela de carregamento** com uma barra para cada coisa lida em segundo plano.
- Atualiza-se sozinho pelas versões deste repositório, **perguntando antes de instalar qualquer coisa**.

## Segurança: o que o Flöde nunca faz sozinho

- **Nunca** desinstala, apaga um backup, remove um disco USB, apaga uma conta nem formata um disco **sem perguntar**. Ações perigosas abrem uma
  confirmação e o foco começa na resposta segura.
- Nunca apaga nada fora das pastas que ele gerencia e nunca aceita `..` num caminho.
- Lembre-se: **não existe lixeira**. O que é apagado não volta.
- Ao copiar ou mover arquivos, o original **só é mexido depois que a cópia termina**, e uma **checagem SHA-256** opcional pode provar que a cópia é
  idêntica. Se a checagem falhar, o Flöde pergunta o que você quer: conferir de novo, copiar tudo outra vez ou desistir e manter o original.
- Nunca fala por conta própria com servidores que você não configurou (veja [Privacidade](#privacidade)).
- O seu token de VPN, endereços e qualquer dado pessoal são criados no **seu** console. O pacote do programa não leva nenhum deles.

## Privacidade

- As configurações, repositórios e credenciais que você digita ficam guardados **no console**. Não existe conta em nenhum servidor deste projeto e as
  senhas nunca aparecem na página web.
- **Dados anônimos de uso (ligado por padrão; desligue em *Configurações > Versão > Enviar dados anônimos*):** ao abrir, o programa envia uma
  pequena mensagem com um ID aleatório criado na primeira execução (não é número de série nem conta), o número da versão, o idioma e o número do
  firmware. Não envia o endereço IP, o país nem a cidade. Serve apenas para saber quais idiomas importam e melhorar o programa. Com a opção desligada,
  nada é enviado.
- O programa consulta a última versão publicada neste repositório para saber se há uma mais nova e pergunta antes de baixar ou instalar qualquer coisa.
- Fora isso, só fala com o que você configura: seus servidores e aparelhos e, se você ligar, o provedor de VPN e o download opcional de imagens.

## Requisitos

- Um PlayStation 4 que o seu **dono** preparou para rodar aplicativos adicionais. O Flöde foi desenvolvido e testado num console e numa versão de firmware; os demais não foram testados.
- Uma rede local. Para os repositórios: um servidor **HTTP**, **Samba (SMB1)** ou **FTP**. Use **endereços IP**, não nomes de host.
- Opcional: um disco USB formatado como **exFAT** (o FAT32 não guarda arquivos acima de 4 GB) para cópias e movimentações.
- Opcional: uma conta de VPN, só se você quiser a VPN embutida.

## Instalação

1. Baixe o pacote da versão mais recente na página de [**Releases**](../../releases/latest) deste repositório.
2. Instale-o pelo método que você normalmente usa para os seus próprios aplicativos.
3. Abra o **Flöde**. Na primeira vez ele mostra uma tela de carregamento enquanto prepara seu agente auxiliar e lê seus repositórios, discos e rede.

## Começando em cinco passos

1. **Adicione um repositório:** *Configurações > Repositórios > Adicionar*. Escolha o tipo e digite um endereço como `smb://192.168.1.10/pasta` ou `ftp://192.168.1.20/arquivos`.
2. Abra **Repositórios**, escolha um item e baixe. Acompanhe em **Transferências**.
3. Com *instalar automaticamente* ligado, cada pacote é instalado assim que chega. Caso contrário, confirme quando for perguntado.
4. Para guardar cópias: em **Armazenamento**, escolha um disco USB para backup; depois, em **Biblioteca**, segure **Quadrado** num item.
5. Para liberar espaço: em **Biblioteca**, selecione os itens, aperte **OPTIONS** e escolha **Mover item(ns) selecionado(s)**. As opções mostram o espaço
   de cada lugar; escolher um disco USB move, escolher o armazenamento interno ou estendido traz os arquivos de volta.

## Controles

| Botão | Ação |
|---|---|
| **X** | Abrir / confirmar |
| **Círculo** | Voltar / cancelar |
| **Quadrado** | Ação principal da tela (toque) e copiar / mais (segurar) |
| **Triângulo** | Ação secundária da tela |
| **L1 / R1** | Aba anterior / seguinte |
| **L2 / R2** | Página anterior / seguinte |
| **R3** | Filtrar por local de armazenamento (Biblioteca) |
| **OPTIONS** | Menu da tela |
| **Touchpad** | Pesquisa e navegação por toque |

Os botões que importam em cada tela aparecem sempre no rodapé.

## Ferramentas de rede

Abra a aba **Rede**. **Triângulo** executa o *Teste de rede*, **Círculo** abre o *Teste de velocidade* e **OPTIONS** tem os dois, além das cores do tráfego,
dos componentes da topologia e de um glossário.

### Teste de rede
Percorre o caminho do console até a internet, passo a passo, e termina com um relatório que qualquer pessoa entende:

| Passo | Pergunta |
|---|---|
| 1 | O PS4 recebeu uma rede (IP, roteador, DNS)? |
| 2 | O roteador responde? |
| 3 | A internet responde por número? |
| 4 | O DNS funciona? |
| 5 | Os nomes de sites são encontrados? |
| 6 | A conexão segura (HTTPS) abre? |
| 7 | O programa consegue mesmo baixar? |
| 8 | A data e a hora do console estão certas? |
| 9 | Qual a velocidade de um download rápido? |
| 10 | Se a VPN está ligada: o túnel carrega a conexão? |

Cinco blocos (**PS4 > Roteador > Modem / provedor > DNS > Sites seguros**) ficam verdes, amarelos ou vermelhos, e o primeiro vermelho é **onde o sinal para**.
Abaixo deles, um veredito em linguagem simples diz o que fazer: reiniciar o modem, trocar o DNS, acertar o relógio, desligar um filtro. O mesmo relatório vai
para o Log. O teste sempre termina sozinho, em no máximo 75 segundos.

### Teste de velocidade
Latência, jitter, download e upload pelo mesmo caminho que o programa usa para o seu próprio tráfego (pela VPN quando ela está ligada), com gráficos
ao vivo, o servidor usado e o tempo que levaria para baixar 1, 10 e 50 GB.

### VPN
Um cliente embutido baseado no protocolo WireGuard, que funciona com os principais provedores. Reconecta sozinho após uma queda de internet, tenta outro
servidor próximo se um não responder e permite escolher o servidor **antes** de conectar.

## Como funciona

O aplicativo roda numa área restrita do console. Para listar o que está instalado, usar discos USB e chamar o instalador, ele conta com um pequeno
programa auxiliar, o **agente**, que roda no console com mais permissões e responde a requisições HTTP no próprio console.

```
+-------------------------------+      HTTP (só no console)      +------------------------------+
|  Flöde (aplicativo, C++)      | -----------------------------> |  Agente (C)                  |
|  interface SDL2, downloads,   |                                |  itens instalados, instalador|
|  repositórios, VPN, página web| <----------------------------- |  discos USB, ações do sistema|
+---------------+---------------+                                +------------------------------+
                | HTTP / Samba (SMB1) / FTP
                v
      seu NAS, computador ou servidor
```

O aplicativo inicia o agente sozinho quando precisa. A interface é desenhada com SDL2; as telas, a página web e as páginas de celular compartilham as
mesmas traduções.

## Limitações conhecidas

- O suporte a SMB é **somente SMB1**; servidores modernos precisam permiti-lo.
- Algumas ações dependem do agente e do software de sistema do console; um agente antigo mostra uma mensagem clara em vez de falhar.
- As ações de energia são pedidos ao software de sistema do console e podem se comportar de forma diferente em outros firmwares.
- Uma instalação movida só abre enquanto o seu disco USB estiver conectado.

## Componentes de terceiros

O Flöde é construído com estes projetos e agradece a eles. Cada um mantém a sua licença; leia-as nos respectivos repositórios.

- SDL2 (libsdl-org)
- libwebp (Google)
- bibliotecas stb (Sean Barrett)
- SQLite
- Noto Sans (Google), sob a SIL Open Font License
- O protocolo WireGuard (WireGuard é marca registrada de Jason A. Donenfeld)
- LLVM / clang

## Licença

Veja o arquivo `LICENSE` na raiz do repositório. Os componentes de terceiros mantêm suas próprias licenças.

<p align="center">
  <img src="res/olverdesk-banner.png" alt="OlverDesk — Acesso remoto sob seu controle" width="960">
</p>

<h1 align="center">OlverDesk</h1>
<p align="center"><strong>Acesso remoto de código aberto, com autonomia e infraestrutura própria.</strong></p>
<p align="center">Projeto independente baseado no RustDesk, com foco em privacidade, segurança, personalização e manutenção sustentável.</p>

<p align="center">
  <a href="https://www.gnu.org/licenses/agpl-3.0.html"><img alt="Licença AGPL-3.0" src="https://img.shields.io/badge/License-AGPL--3.0-2563eb?style=flat-square"></a>
  <img alt="Rust" src="https://img.shields.io/badge/Rust-111827?style=flat-square&logo=rust&logoColor=white">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white">
  <img alt="Self-hosted" src="https://img.shields.io/badge/Self--Hosted-087e8b?style=flat-square">
  <img alt="Em desenvolvimento" src="https://img.shields.io/badge/Status-Em%20desenvolvimento-d97706?style=flat-square">
  <a href="https://github.com/rustdesk/rustdesk"><img alt="Base RustDesk" src="https://img.shields.io/badge/Upstream-RustDesk-334155?style=flat-square&logo=github"></a>
</p>

<p align="center">
  <a href="#visão-geral">Visão geral</a> ·
  <a href="#recursos">Recursos</a> ·
  <a href="#início-rápido">Instalação</a> ·
  <a href="#servidor-próprio">Servidor</a> ·
  <a href="#compilação">Compilação</a> ·
  <a href="#identidade-visual">Marca</a> ·
  <a href="#atualizações">Atualizações</a> ·
  <a href="#segurança-e-privacidade">Segurança</a> ·
  <a href="#licença-e-créditos">Licença</a>
</p>

---

## Visão geral

O **OlverDesk** é um fork público do [RustDesk](https://github.com/rustdesk/rustdesk), uma solução de acesso remoto desenvolvida principalmente em Rust, com interface moderna em Flutter. O objetivo é manter uma distribuição independente, com identidade própria, configuração simplificada e possibilidade de utilizar servidores de identificação e retransmissão auto-hospedados.

O projeto busca preservar as funcionalidades da base original, incorporar correções upstream de forma controlada e facilitar a utilização em computadores pessoais, ambientes de suporte técnico autorizado e homelabs.

| Princípio | Direção do projeto |
| :--- | :--- |
| **Autonomia** | Permitir o uso de infraestrutura própria, sem dependência obrigatória de um servidor público. |
| **Privacidade** | Priorizar minimização de dados e transparência nas comunicações de rede. |
| **Segurança** | Revisar dependências, alterações upstream e distribuição de executáveis. |
| **Compatibilidade** | Preservar os recursos existentes e validar regressões antes de cada lançamento. |
| **Código aberto** | Respeitar a AGPL-3.0 e reconhecer os autores do projeto original. |

> [!IMPORTANT]
> O OlverDesk está em desenvolvimento. Este README descreve a base herdada do RustDesk e o planejamento do fork; não certifica que as modificações, builds, integrações ou atualizações automáticas já estejam implementadas ou homologadas. Não confunda releases oficiais do RustDesk com releases do OlverDesk.

## Recursos

### Base funcional herdada do RustDesk

| Recurso | Descrição |
| :--- | :--- |
| Acesso remoto | Visualização e controle de uma sessão autorizada. |
| Conexão direta ou relay | Comunicação entre pares quando possível, ou retransmissão através de servidor. |
| Transferência de arquivos | Envio e recebimento de arquivos conforme permissões e plataforma. |
| Área de transferência | Compartilhamento de conteúdo entre dispositivos compatíveis. |
| Áudio e vídeo | Serviços de captura e transmissão conforme suporte da plataforma. |
| Túneis TCP | Encaminhamento de conexões em cenários suportados. |
| Servidor próprio | Uso de serviços de identificação (HBBS) e relay (HBBR). |
| Comunicação criptografada | Mecanismos de segurança da base RustDesk; validar configuração e identidade do servidor. |

### Plataformas

| Plataforma | Base upstream | OlverDesk |
| :--- | :--- | :--- |
| Windows | Cliente desktop | Plataforma inicial pretendida; build e testes pendentes |
| Linux | Cliente desktop | Homologação pendente |
| macOS | Cliente desktop | Homologação pendente |
| Android | Cliente móvel | Homologação pendente |
| iOS | Cliente móvel | Homologação pendente; recursos dependem das restrições do sistema |

A disponibilidade de funções varia conforme o sistema operacional, permissões e versão. O suporte indicado na base upstream não equivale à homologação de uma distribuição personalizada.

## Início rápido

### Para usuários

1. Consulte a seção **Releases** deste repositório para localizar uma versão OlverDesk aprovada, quando estiver disponível.
2. Verifique a origem, assinatura ou hash publicado do instalador, quando disponíveis.
3. Instale ou execute o cliente conforme as instruções da release.
4. Configure o servidor privado e sua chave pública, caso a versão não venha pré-configurada.
5. Inicie uma sessão somente com autorização do responsável pelo dispositivo remoto.

Enquanto não houver release própria validada, os binários disponíveis no [RustDesk oficial](https://github.com/rustdesk/rustdesk/releases) são do projeto upstream, e não do OlverDesk. As [versões nightly](https://github.com/rustdesk/rustdesk/releases/tag/nightly) upstream são experimentais.

### Configuração do cliente

No cliente baseado no RustDesk, abra as configurações de rede e localize os campos do servidor ID/Relay.

| Campo | Exemplo de configuração |
| :--- | :--- |
| Servidor ID | `vpn.exemplo.com:21116` |
| Servidor Relay | `vpn.exemplo.com:21117` |
| Servidor API | Vazio para o servidor OSS padrão |
| Key | Conteúdo da chave pública `id_ed25519.pub` do servidor |

O endereço acima é apenas ilustrativo: substitua pelo endereço realmente alcançável pelos dispositivos. Nunca distribua a chave privada `id_ed25519`, senhas, tokens Cloudflare ou credenciais no código-fonte.

Acesse a [documentação upstream de configuração do cliente](https://rustdesk.com/docs/en/self-host/client-configuration/) para detalhes adicionais.

## Servidor próprio

O servidor OSS é mantido em um [repositório separado do RustDesk](https://github.com/rustdesk/rustdesk-server). Não é necessário compilar o servidor a partir deste repositório do cliente.

```mermaid
flowchart LR
    A[Cliente A] --> B[HBBS - ID e rendezvous]
    C[Cliente B] --> B
    A <-. conexão direta quando possível .-> C
    A <--> D[HBBR - relay]
    D <--> C
```

### Portas usuais do servidor OSS

| Porta | Protocolo | Função |
| :--- | :--- | :--- |
| 21115 | TCP | Teste de NAT |
| 21116 | TCP/UDP | Identificação, rendezvous e conexão |
| 21117 | TCP | Relay |
| 21118–21119 | TCP | WebSocket, quando necessário |

### Docker e CasaOS

O cenário pretendido é executar HBBS/HBBR utilizando as imagens do projeto original, com volumes persistentes e acesso restrito. Para instalar, siga o [guia oficial Docker do RustDesk Server OSS](https://rustdesk.com/docs/en/self-host/rustdesk-server-oss/docker/). O servidor pode ser instalado em uma máquina Linux compatível, inclusive ARM64 quando a imagem e o host suportarem a arquitetura.

### Cloudflare Zero Trust e CGNAT

Um cenário planejado para o OlverDesk é utilizar Cloudflare Tunnel com roteamento de rede privada e clientes Cloudflare One Client (WARP) autenticados. Um hostname HTTP publicado no Cloudflare Tunnel não substitui o transporte TCP/UDP do RustDesk. É necessário configurar rotas, políticas, portas e conectividade dos dispositivos; a topologia precisa de testes de ponta a ponta.

Referências: [RustDesk Server OSS](https://rustdesk.com/docs/en/self-host/rustdesk-server-oss/) e [Cloudflare — roteamento de rede privada](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/private-net/cloudflared/connect-cidr/).

## Arquitetura do código

A organização abaixo corresponde à estrutura descrita no README original anexado, e não a uma auditoria do código atual do fork.

| Caminho | Responsabilidade |
| :--- | :--- |
| [`flutter/`](flutter/) | Interface desktop e móvel em Flutter. |
| [`src/client.rs`](src/client.rs) | Inicialização de conexões entre pares. |
| [`src/server/`](src/server/) | Serviços de áudio, vídeo, entrada, clipboard e rede. |
| [`src/rendezvous_mediator.rs`](src/rendezvous_mediator.rs) | Comunicação com rendezvous e negociação de conexões. |
| [`src/platform/`](src/platform/) | Integrações específicas dos sistemas operacionais. |
| [`libs/hbb_common/`](libs/hbb_common/) | Configuração, abstrações TCP/UDP e utilitários compartilhados. |
| [`libs/base/`](libs/base/) | Protobuf, operações de arquivos e código de plataforma. |
| [`libs/scrap/`](libs/scrap/) | Captura de tela e codecs de vídeo. |
| [`libs/enigo/`](libs/enigo/) | Controle de teclado e mouse. |
| [`libs/clipboard/`](libs/clipboard/) | Integração da área de transferência. |
| [`src/ui/`](src/ui/) | Interface Sciter legada, depreciada na documentação original. |
| [`.github/workflows/`](.github/workflows/) | Automação, integração contínua e builds. |

## Compilação

### Preparar o ambiente

A base possui componentes Rust, C/C++ e Flutter. A instalação exata depende da revisão do código, da plataforma e dos manifests de dependências. Utilize as versões exigidas pelo checkout e pelos workflows daquela revisão.

| Ferramenta | Finalidade |
| :--- | :--- |
| [Rust / Cargo](https://rustup.rs/) | Compilação do núcleo Rust |
| [Flutter](https://docs.flutter.dev/get-started/install) | Interface gráfica moderna |
| [vcpkg](https://github.com/microsoft/vcpkg) | Dependências C/C++ |
| Git | Checkout e submódulos |
| CMake, Clang e toolchain C/C++ | Compilação de dependências nativas, conforme plataforma |

Clone o endereço deste fork, substituindo o placeholder pelo URL mostrado no botão **Code** do GitHub:

```bash
git clone --recurse-submodules <URL_DO_FORK> OlverDesk
cd OlverDesk
git submodule update --init --recursive
```

### Windows, Linux e macOS

Priorize a versão Flutter. Consulte os comandos e versões definidos no [workflow Flutter upstream](https://github.com/rustdesk/rustdesk/blob/master/.github/workflows/flutter-build.yml) e no [guia oficial de compilação](https://rustdesk.com/docs/en/dev/build/), adaptando-os à revisão do fork. Não execute automaticamente scripts ou binários de terceiros sem revisar a procedência.

O README original contém um caminho de compilação **Sciter legado**, com `VCPKG_ROOT`, `libvpx`, `libyuv`, `opus`, `aom` e `cargo run`. Os comandos antigos para Ubuntu 18, Debian 10, Fedora 28, CentOS 8 e a revisão vcpkg de 2023 não devem ser considerados recomendações atuais sem nova verificação. O material integral anterior foi preservado em `docs/README-rustdesk-original.md` para consulta histórica.

### Compilação com Docker (método upstream legado)

O Dockerfile e o comando de build descritos pelo README original permitem compilar em um ambiente isolado, se ainda estiverem presentes e compatíveis na revisão utilizada. Revise a imagem, o Dockerfile e suas dependências antes de executar.

```bash
git submodule update --init --recursive
docker build -t olverdesk-builder .
```

```bash
docker run --rm -it \
  -v "$PWD:/home/user/rustdesk" \
  -v olverdesk-git-cache:/home/user/.cargo/git \
  -v olverdesk-registry-cache:/home/user/.cargo/registry \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  olverdesk-builder
```

O procedimento original permite acrescentar `--release` e indica a saída em `target/debug/rustdesk` ou `target/release/rustdesk`. Isso não garante a geração de um instalador Windows nem de uma versão Flutter personalizada. Execute os comandos na raiz do projeto. Consulte os workflows da revisão para empacotamento e builds de produção.

## Atualizações

A estratégia proposta é acompanhar o RustDesk original sem sobrescrever as modificações do OlverDesk.

```mermaid
flowchart TD
    A[RustDesk upstream] --> B[Sincronização da master]
    B --> C[Revisão de alterações e dependências]
    C --> D[Integração na branch olverdesk]
    D --> E[Build e testes]
    E --> F{Aprovação}
    F -->|Aprovado| G[Release OlverDesk]
    F -->|Reprovado| H[Correção ou bloqueio]
    G --> I[Distribuição de atualização verificada]
```

| Branch | Finalidade proposta |
| :--- | :--- |
| `master` | Acompanhar a base original do RustDesk. |
| `olverdesk` | Identidade, configurações, documentação e código próprio. |

O agendamento por GitHub Actions é uma proposta de automação da sincronização; seu funcionamento precisa ser confirmado na aba Actions. Uma sincronização de commits não cria, por si só, novas releases, nem atualiza os computadores dos usuários. O atualizador próprio, seu endpoint, sua assinatura e seu mecanismo de recuperação ainda precisam ser implementados e testados.

## Segurança e privacidade

A segurança é um processo contínuo, não uma garantia absoluta. O OlverDesk adota como objetivos de engenharia:

- Revisão de diffs upstream, código nativo, scripts de compilação e dependências.
- Verificação de destinos de rede, telemetria e tratamento de dados sensíveis.
- Execução de testes automatizados e testes nativos em ambientes representativos.
- Controle de permissões do CI/CD e fixação de dependências críticas conforme viabilidade.
- Distribuição de artefatos verificáveis, assinatura de atualizações e proteção contra rollback indevido.
- Preservação das configurações e recuperação segura após falhas de atualização.
- Acesso remoto exclusivamente autorizado, com credenciais protegidas.

Nenhuma auditoria integral do fork, ausência de telemetria, certificação de segurança ou ganho de desempenho é declarada por este README. Evite expor servidores indiscriminadamente e mantenha segredos fora do repositório público.

### Relato de vulnerabilidades

Não publique senhas, chaves, detalhes exploráveis ou dados pessoais em issues públicas. Utilize o canal privado de relato de vulnerabilidades do GitHub, se habilitado pelo mantenedor, ou solicite um canal seguro antes de enviar informações sensíveis. Para vulnerabilidades da base original, consulte o [canal de segurança upstream](https://github.com/rustdesk/rustdesk/security).

## Roadmap

- [x] Definir o OlverDesk como fork público baseado no RustDesk.
- [x] Preparar identidade visual e README próprios (arquivos fornecidos para integração).
- [ ] Confirmar a sincronização automática com o upstream.
- [ ] Integrar a marca no cliente e nos instaladores.
- [ ] Configurar servidor ID/Relay e chave pública de forma segura.
- [ ] Compilar e homologar o cliente Windows x64.
- [ ] Validar conectividade CasaOS, Cloudflare e CGNAT.
- [ ] Implantar auditoria de dependências, regressão e testes de segurança.
- [ ] Implementar releases próprias e atualização verificável.
- [ ] Avaliar API comunitária opcional e demais plataformas.

## Capturas de tela

As imagens abaixo pertencem ao **RustDesk original**, conforme o README de origem. São referências da base funcional, não capturas de uma versão compilada do OlverDesk.

<details>
<summary>Gerenciador de conexões</summary>

![RustDesk upstream — Gerenciador de conexões](https://github.com/rustdesk/rustdesk/assets/28412477/db82d4e7-c4bc-4823-8e6f-6af7eadf7651)

</details>
<details>
<summary>Sessão de acesso remoto Windows</summary>

![RustDesk upstream — Sessão Windows](https://github.com/rustdesk/rustdesk/assets/28412477/9baa91e9-3362-4d06-aa1a-7518edcbd7ea)

</details>
<details>
<summary>Transferência de arquivos e túneis TCP</summary>

![RustDesk upstream — Arquivos](https://github.com/rustdesk/rustdesk/assets/28412477/39511ad3-aa9a-4f8c-8947-1cce286a46ad)

![RustDesk upstream — Túneis TCP](https://github.com/rustdesk/rustdesk/assets/28412477/78e8708f-e87e-4570-8373-1360033ea6c5)

</details>

## Identidade visual

A marca OlverDesk utiliza uma linguagem visual minimalista, com azul-marinho, azul-ciano e branco. Os recursos gráficos estão em `res/`, separados dos arquivos originais do RustDesk.

| Recurso | Arquivo | Aplicação |
| :--- | :--- | :--- |
| Logotipo | [`olverdesk-logo.png`](res/olverdesk-logo.png) | Marca horizontal com transparência, para fundos claros |
| Logotipo claro | [`olverdesk-logo-light.png`](res/olverdesk-logo-light.png) | Aplicações sobre fundo claro |
| Logotipo escuro | [`olverdesk-logo-dark.png`](res/olverdesk-logo-dark.png) | Aplicações sobre fundo azul-marinho |
| Banner | [`olverdesk-banner.png`](res/olverdesk-banner.png) | Cabeçalho do repositório |
| Ícone | [`olverdesk-icon.png`](res/olverdesk-icon.png) | Interface e materiais digitais |
| Ícone Windows | [`olverdesk-icon.ico`](res/olverdesk-icon.ico) | Recurso para integração ao executável e instalador |
| Guia visual | [`olverdesk-brand-guide.png`](res/olverdesk-brand-guide.png) | Referência da identidade aprovada |

Paleta de referência: `#0B1D3B` (azul-marinho), `#123A6B` (azul profundo), `#00B4E6` (ciano) e `#FFFFFF` (branco). A integração desses arquivos ao cliente e aos instaladores ainda precisa ser realizada.

## Contribuição

Contribuições em código, testes, documentação, acessibilidade e traduções são bem-vindas. Antes de propor uma alteração, revise o comportamento existente, explique o problema, inclua evidências e informe os testes realizados. Consulte o [guia de contribuição herdado](docs/CONTRIBUTING.md).

Ao abrir uma issue, inclua versão, sistema operacional, arquitetura, passos de reprodução e logs sanitizados. Não inclua identificadores sensíveis ou credenciais.

## Documentação e comunidade

| Recurso | Link |
| :--- | :--- |
| Projeto original | [RustDesk no GitHub](https://github.com/rustdesk/rustdesk) |
| Documentação | [rustdesk.com/docs](https://rustdesk.com/docs/en/) |
| FAQ upstream | [Perguntas frequentes](https://github.com/rustdesk/rustdesk/wiki/FAQ) |
| Servidor OSS | [rustdesk-server](https://github.com/rustdesk/rustdesk-server) |
| Exemplo de servidor | [rustdesk-server-demo](https://github.com/rustdesk/rustdesk-server-demo) |
| Traduções originais | [Português (Brasil)](docs/README-PTBR.md) · [Português (Portugal)](docs/README-PTPT.md) · [README original](docs/README-rustdesk-original.md) |
| Comunidade upstream | [Discord](https://discord.gg/nDceKgxnkV) · [Reddit](https://www.reddit.com/r/rustdesk) · [YouTube](https://www.youtube.com/@rustdesk) · [X](https://twitter.com/rustdesk) |
| Distribuição upstream | [F-Droid](https://f-droid.org/en/packages/com.carriez.flutter_hbb) · [Flathub](https://flathub.org/apps/com.rustdesk.RustDesk) |

## Licença e créditos

O OlverDesk é um projeto independente derivado do RustDesk e deve preservar os avisos de copyright, a licença e os créditos do código original. O código derivado permanece sujeito à [GNU Affero General Public License, versão 3](https://www.gnu.org/licenses/agpl-3.0.html), observadas as licenças específicas de componentes de terceiros. Ao distribuir binários, disponibilize o código-fonte correspondente de acordo com a licença; observe também as obrigações aplicáveis a versões modificadas acessíveis pela rede.

Agradecemos aos desenvolvedores e colaboradores do RustDesk, do ecossistema Rust, Flutter e das demais dependências. O OlverDesk não é uma distribuição oficial nem implica endosso do RustDesk.

> [!CAUTION]
> **Uso responsável:** este software destina-se exclusivamente ao acesso autorizado. Não utilize o programa para invasão de privacidade, vigilância não consentida, acesso indevido ou outras atividades ilegais. A responsabilidade pelo uso é do operador, nos termos da legislação e das licenças aplicáveis.

---

<p align="center"><strong>OlverDesk</strong><br>Acesso remoto sob seu controle.<br><sub>Projeto independente · Open Source · Baseado no RustDesk</sub></p>

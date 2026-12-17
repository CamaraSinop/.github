<div align="center">

# 🏛️ Câmara Municipal de Sinop
### Tecnologia feita em casa, a serviço do cidadão

[Site oficial](https://www.sinop.mt.leg.br/) · [Portal da Transparência](https://www.sinop.mt.leg.br/prestacao-contas) · [Apresentação do aplicativo](https://camarasinop.github.io/app-camara-apresentacao/)

</div>

---

## ⭐ Em destaque

### 🎙️ [Painel de Controle de Vereadores](https://github.com/CamaraSinop/Painel-de-controle-vereadores) — em produção

Sistema de **controle de tribuna** usado nas sessões plenárias: tempo de fala, apartes e telão, com acionamento de hardware.

- **Painel do Presidente:** controle total da sessão em uma tela.
- **Cronômetro do orador** com alertas visuais (verde, amarelo, vermelho) e **cronômetro de apartes** dedicado.
- **Telão do plenário:** janela independente com orador, foto, partido e tempo.
- **Arduino:** acionamento automático de relés de microfones e luzes de bancada.
- **Transmissão ao vivo:** servidor web com WebSocket para o OBS Studio (lower thirds) e tablets.
- Python, PyQt6 e Arduino, com instalador para Windows.

### 📱 Aplicativo da Câmara — Android, iPhone e site

Um só aplicativo, desenvolvido e mantido pela equipe de tecnologia da própria Câmara, sem depender de fornecedor externo para evoluir.

| Para quem | O que resolve |
|---|---|
| **Cidadão** | Abre chamados de Ouvidoria, e-SIC e LGPD com foto ou PDF e acompanha a resposta; acessa Transparência, sessões e leis |
| **Servidor em admissão** | Envia os 27 documentos do check-list pelo celular; o RH aprova ou recusa com o motivo, e o aviso chega na hora |
| **Gabinete** | Registra a atividade no dia, com foto e local, e gera o relatório da verba indenizatória em PDF |
| **RH e setores** | Painel único; cada setor vê só as funções que o administrador liberou |

**👉 [Veja a apresentação e as telas](https://camarasinop.github.io/app-camara-apresentacao/)** (dados fictícios)

### Feito com cuidado

- **Segurança desde o projeto:** o aplicativo nunca grava direto no banco; toda ação passa pelo servidor, que confere sessão e permissão. Senha trocada ou conta desligada derruba as sessões antigas.
- **342 verificações automatizadas** percorrem cadastro, permissões, isolamento entre gabinetes e sessão revogada, sempre em ambiente de teste com dados fictícios.
- **Auditoria de segurança documentada** antes do lançamento: segredos, autenticação, dados pessoais, mapa de ameaças e checklist, cada afirmação com evidência no código.
- **LGPD e LAI levadas a sério:** levantamento do que é público e do que é restrito, guarda e descarte, para validação da Procuradoria.
- **Android e iPhone nativos**, lado a lado, com a mesma identidade visual e o brasão oficial.

> Situação: em preparação para o lançamento.

---

## 🚀 Missão tecnológica

- **Transparência e cidadania:** plataformas que facilitam o acesso à informação pública e ao processo legislativo.
- **Modernização administrativa:** sistemas internos que digitalizam fluxos e dão controle aos dados institucionais.
- **Soluções sob medida:** software e hardware pensados para as sessões plenárias e para a administração pública.

## 💻 Tecnologias

| Área | Ferramentas |
|---|---|
| Aplicativos | Kotlin e Jetpack Compose (Android), Swift e SwiftUI (iPhone) |
| Site | React, TypeScript |
| Servidor | Firebase (Node.js), Go, Python |
| Infraestrutura | Docker, Ubuntu Server |
| Hardware e IoT | Arduino e ESP32 para automação do plenário |

## 📌 Sistemas

- **Aplicativo da Câmara** — cidadão, admissão, gabinetes e RH, em Android, iPhone e site.
- **[Painel de controle de vereadores](https://github.com/CamaraSinop/Painel-de-controle-vereadores)** — controle de tribuna: tempo de fala, apartes e telão, com Arduino.
- **CâmaraGestão** — helpdesk e gestão de ativos de TI.
- **Automação de plenário** — relés de segurança e canais de áudio nas sessões públicas.

## 👤 Quem constrói

Concepção, desenvolvimento e documentação por **[Carlos H. Almeida](https://github.com/almeidasinop)**, setor de tecnologia da Câmara Municipal de Sinop.

---

<div align="center"><sub>Câmara Municipal de Sinop · Poder Legislativo · Trabalhando por uma cidade mais inovadora</sub></div>

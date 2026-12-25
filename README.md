<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Rádio" width="100%"></a>

# 📻 Nexora Rádio · App Próprio para Emissoras

![Status](https://img.shields.io/badge/Status-Em_Produ%C3%A7%C3%A3o-success?style=for-the-badge)
![Flutter](https://img.shields.io/badge/Flutter-SDK-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-Language-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Provider_Pattern-003B57?style=for-the-badge)

> **Aviso:** Este é um repositório vitrine. O código-fonte primário desta aplicação é mantido em ambiente privado corporativo. Este documento descreve as decisões de engenharia, a arquitetura de software e os desafios técnicos resolvidos no desenvolvimento deste player de rádio multiplataforma.

> 📻 **Case real:** este motor nasceu do **App Rádio Atalaia**, que desenvolvi na TV Atalaia e que está publicado na Google Play e na App Store. **[Ver o case](https://heitorfmelo.github.io/#atalaia)**

---

## 📸 Telas

<table>
<tr><td width="33%" valign="top"><img src="docs/telas/radio_mare.jpg" alt="Maré FM tocando: régua de sintonia, música do momento e botão grande" width="100%"><br><sub>Maré FM tocando: régua de sintonia, música do momento e botão grande</sub></td><td width="33%" valign="top"><img src="docs/telas/radio_coqueiral.jpg" alt="Cada rádio com as próprias cores, inclusive tema claro" width="100%"><br><sub>Cada rádio com as próprias cores, inclusive tema claro</sub></td><td width="33%" valign="top"><img src="docs/telas/radio_farol.jpg" alt="Troca de rádio por toque, pela régua ou deslizando a capa" width="100%"><br><sub>Troca de rádio por toque, pela régua ou deslizando a capa</sub></td></tr>
<tr><td width="33%" valign="top"><img src="docs/telas/radio_historico.jpg" alt="Tocou agora há pouco: as últimas músicas, com hora e rádio" width="100%"><br><sub>Tocou agora há pouco: as últimas músicas, com hora e rádio</sub></td><td width="33%" valign="top"><img src="docs/telas/radio_menu.jpg" alt="Menu com privacidade, termos, acessibilidade e contato" width="100%"><br><sub>Menu com privacidade, termos, acessibilidade e contato</sub></td><td width="33%" valign="top"><img src="docs/telas/radio_privacidade.jpg" alt="Política de privacidade (LGPD) gerada com os dados da emissora" width="100%"><br><sub>Política de privacidade (LGPD) gerada com os dados da emissora</sub></td></tr>
</table>

<sub>Rádios fictícias de demonstração (Rede Maré).</sub>

---

## 🎯 O desafio

Rádio ao vivo no celular sofre com a economia de bateria do Android e do iPhone: o sistema fecha o app, o áudio para, a conexão cai. O **Nexora Rádio** foi feito para continuar tocando com a tela bloqueada, sobreviver às quedas de sinal e mostrar o que está tocando, com a marca de cada emissora.

## 🧠 Engenharia

* **Áudio em segundo plano** com controles na notificação, nos fones e no Android Auto, e pausa ao tirar o fone ou desconectar o Bluetooth.
* **Prioridade de áudio:** abaixa ou pausa quando chega uma ligação ou outro áudio e volta depois.
* **Tocando agora:** música e artista lidos do próprio stream, com a capa buscada automaticamente.
* **Endereços sem atualizar o app:** a lista de rádios pode vir de uma configuração remota, só por HTTPS.
* **Um app por emissora:** nome, rádios, cores, redes sociais, ícone e tela de abertura vêm de um arquivo de configuração do cliente.
* **Segurança:** Android só aceita HTTPS, licença verificada com assinatura digital e versão da loja com código embaralhado.
* **Audiência:** tempo de escuta e falhas de conexão no Firebase Analytics, só com consentimento do ouvinte.

---

## 🧩 O que o app entrega

| Recurso | Na prática |
|---|---|
| 🔒 **Tela bloqueada** | Toca em segundo plano, com controles na notificação, nos fones e no **Android Auto** |
| 📡 **Várias rádios** | Todas as rádios do grupo num app só, cada uma com as próprias cores e logo |
| 🎵 **Tocando agora** | Música e artista em tempo real, com a capa do álbum buscada automaticamente |
| 🔁 **Reconexão** | Reconecta sozinho quando o sinal cai e troca o stream sem atualizar o app |
| 📞 **Ligações** | Pausa ou abaixa o volume quando chega uma ligação ou outro áudio e volta depois |
| 📊 **Audiência** | Tempo de escuta e falhas de conexão medidos no Firebase |
| 🎨 **Marca da emissora** | Nome, rádios, cores, redes sociais e ícone vêm de um arquivo de configuração por cliente |
| 🏪 **Publicação** | Gerado e publicado na **Google Play** e na **App Store** com a conta da emissora |

Licença acompanhada pela **[Nexora Licenças](https://github.com/heitorfmelo/nexora-licencas)**: se a central sair do ar, os ouvintes continuam ouvindo.

---

## 🛠️ Stack

`Flutter` • `Dart` • `just_audio` • `audio_session` • `Provider` • `connectivity_plus` • `shared_preferences` • `cryptography (Ed25519)` • `Firebase Analytics` • `cached_network_image` • `flutter test`

---

## ✅ Qualidade

**80 testes automatizados**, revisados em dezembro de 2026. Testes do player, da reconexão, da licença e das telas, rodados com `flutter test`.

### 🆕 Novidades (dezembro de 2026)

- Novo item no menu: "Apagar meus dados deste aparelho", que apaga o histórico, a última rádio e a escolha sobre estatísticas. A rádio continua tocando.
- A capa de uma música já encontrada não é buscada de novo: menos consumo de internet e nada de bater no limite do serviço de capas.
- Aviso de transmissão lenta: se a rádio demorar mais de 6 s para começar, a emissora fica sabendo (só com a permissão do ouvinte).

---

<div align="center">

### 💬 Quer o app próprio da sua rádio?

Implantação com a cara da sua empresa e suporte direto comigo.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20R%C3%A1dio)%20e%20quero%20saber%20mais%20sobre%20o%20app%20de%20r%C3%A1dio%20para%20a%20minha%20emissora."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20R%C3%A1dio)%20e%20quero%20saber%20mais%20sobre%20o%20app%20de%20r%C3%A1dio%20para%20a%20minha%20emissora.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>

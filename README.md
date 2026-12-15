# 💎 L U N N A | Haute Joaillerie - The Art of Rarity

**A luz da noite, eternizada. Safiras excepcionais e diamantes extraordinários.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![UI/UX Luxury](https://img.shields.io/badge/UI%2FUX-Haute_Joaillerie-D4C3A3?style=for-the-badge)

[✨ Sobre o Projeto](#-sobre-o-projeto) • [💻 Linguagens & Stack](#-linguagens-e-tecnologias-utilizadas) • [👑 Funcionalidades](#-funcionalidades-principais) • [📁 Estrutura](#-estrutura-de-pastas) • [🚀 Como Executar](#-como-executar-o-projeto)

## 📖 Sobre o Projeto

A **L U N N A Haute Joaillerie** é uma experiência digital imersiva inspirada nas grandes *Maisons* europeias de alta joalheria e relojoaria (estilo Place Vendôme). O projeto foi concebido com foco absoluto em **direção de arte editorial**, **micro-interações cinematográficas**, **glassmorphism** e **engenharia front-end pura**, transmitindo exclusividade, mistério noturno e sofisticação.

Toda a identidade visual foi construída sobre uma paleta autoral rigorosamente equilibrada (**80% Azul Abissal `#010B18`**, **15% Marfim Imperial `#F7F5F0`** e **5% Champagne Sutil `#D4C3A3`**), combinando tipografia serifada clássica (*Cinzel* e *Cormorant Garamond*) com linhas modernas (*Montserrat*).

> 💡 *Projeto desenvolvido originalmente na disciplina de Desenvolvimento de Sistemas e evoluído para portfólio profissional como vitrine de UI/UX Design e Front-end de alto padrão.*

## 💻 Linguagens e Tecnologias Utilizadas

O projeto foi desenvolvido **100% com tecnologias web nativas (Vanilla Stack)**, sem dependência de frameworks pesados, garantindo carregamento leve, controle milimétrico de animações a `60fps` e código limpo:

| Linguagem / Tecnologia | Papel no Projeto |
| :--- | :--- |
| **HTML5 (Semântico)** | Estruturação acessível das seções, modais editoriais (`role="dialog"`, `aria-modal`), catálogo dinâmico e atributos `data-i18n` para internacionalização. |
| **CSS3 (Moderno & Editorial)** | Design System baseado em variáveis (`:root`), CSS Grid, Flexbox, *Glassmorphism* com `backdrop-filter`, animações `@keyframes` com `blur` e responsividade fluida. |
| **JavaScript (ES6+)** | Motor de carrossel infinito via `requestAnimationFrame` com desaceleração suave no hover, vitrine rotativa com *crossfade*, busca instantânea normalizada (sem acentos), modal dinâmico de Dossiê da Criação e sistema completo de internacionalização (`i18n`). |
| **Google Fonts & FontAwesome** | Tipografia editorial (*Cinzel*, *Cormorant Garamond Italic*, *Montserrat*) e iconografia minimalista. |

## 👑 Funcionalidades Principais

### 🌌 1. Atmosfera Sensorial & Hero Glassmorphism
* **Halo de Refração Lunar:** Efeito de iluminação radial que acompanha suavemente o movimento do cursor pela tela.
* **Ambiente Sonoro da Maison:** Player de áudio discreto integrado à interface com controle manual de reprodução/mudo.
* **Header Retrátil (*Scroll-Shrink*):** Cabeçalho fixo que se adapta suavemente ao rolar a página, ganhando fundo translúcido escuro e linha divisória ultrafina em champagne.

### 💍 2. Carrossel Infinito & Dossiê Editorial da Criação
* **Fluxo Contínuo com Desaceleração Suave:** Carrossel horizontal movido por `requestAnimationFrame` com controles de direção e pausa gradual automática ao passar o mouse sobre qualquer joia.
* **Dossiê da Criação (*Quick View*):** Ao clicar na imagem ou no título de qualquer peça, abre um modal editorial com foto ampliada, especificações técnicas (*Ouro Branco 18k · Lapidação Exclusiva · Certificado de Raridade*), descrição e botão direto para atendimento privado.

### ✨ 3. Vitrine Rotativa das 5 Joias Icônicas (*Savoir-Faire*)
* **Transição Cinematográfica:** Alternância automática e manual (`01` a `05`) entre as 5 peças mais emblemáticas da Maison (*Blue Diamond Supreme*, *Majestoso Royal Blue*, *Ocean Whisper*, *Electric Neon* e *Velvet Violet*) com efeito de *crossfade*, desfoque suave e micro-zoom.
* **Ficha Técnica Sincronizada:** Exibição dinâmica de quilatagem, metal nobre, certificação/origem e link personalizado para o Concierge.

### 🗂️ 4. Catálogo Completo por Categorias & Busca em Tempo Real
* **10 Categorias Navegáveis:** Modal de catálogo completo para *Acessórios, Anéis, Brincos, Casamentos, Colares, Femininos, Masculinos, Presentes, Pulseiras* e *Relógios* (incluindo sub-carrosséis exclusivos para *Acessórios* e *Casamentos*).
* **Pesquisa Privada Instantânea:** Busca em tempo real com normalização de caracteres e suporte a sinônimos multilíngues (ex: pesquisar *"Ring"*, *"Anillo"* ou *"Safira"* filtra categorias e criações instantaneamente).

### 🌍 5. Internacionalização Dinâmica (`PT-BR` · `ES` · `EN`)
* **Troca Instantânea de Idioma:** Todo o conteúdo textual, placeholders de busca, títulos de categorias, dossiês, vitrine rotativa e rodapé institucional são traduzidos dinamicamente sem recarregar a página, salvando a preferência no `localStorage`.

### 🏛️ 6. *The House* & Concierge Privativo
* **Manifesto & Os 5 Pilares L U N N A:** Narrativa inspirada no legado de Coco Chanel, acompanhada pelos pilares **L**uxo, **U**nicidade, **N**obreza, **N**otabilidade e **A**utenticidade, além de Missão, Visão e Valores.
* **Atendimento Concierge & Área Privativa:** Integração direta com WhatsApp com mensagens contextualizadas por peça e modal de acesso VIP.

## 📁 Estrutura de Pastas

```text
lunna-haute-joaillerie/
├── index.html          # Estrutura completa, Design System CSS e lógica JavaScript
├── audio.mp3           # Trilha sonora ambiente da Maison
├── Imagens/            # Gemas principais, logotipo, favicon e textura de fundo
├── Anéis/              # Catálogo fotográfico de anéis
├── Brincos/            # Catálogo fotográfico de brincos
├── Colares/            # Catálogo fotográfico de colares
├── Pulseiras/          # Catálogo fotográfico de pulseiras
├── Relogios/           # Catálogo fotográfico de alta relojoaria
├── Casamentos/         # Coleção especial para casamentos
├── feminina/           # Seleção feminina
├── Masculinos/         # Seleção masculina
├── Presentes/          # Curadoria de presentes
└── README.md           # Documentação do projeto
```

## 🚀 Como Executar o Projeto

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/seu-usuario/lunna-haute-joaillerie.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd lunna-haute-joaillerie
   ```

3. **Execute no navegador:**
   * Abra o arquivo `index.html` diretamente no navegador ou utilize a extensão **Live Server** no VS Code para uma experiência local completa (incluindo o carregamento do áudio ambiente).

---

*Nota Acadêmica: Projeto demonstrativo desenvolvido para fins educacionais e de portfólio; não representa uma oferta comercial real.*

Desenvolvido com dedicação e precisão estética por **Stefany Mazzei**

[![Email](https://img.shields.io/badge/Email-stefanymsc64%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:stefanymsc64@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-(11)%2097486--6465-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/5511974866465)

</div>

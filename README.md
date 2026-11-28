# 🍃 Levve - Lista de Compras Inteligente

> **Sua lista de compras leve, moderna e impulsionada por Inteligência Artificial.**

O **Levve** é uma aplicação web (Single Page Application) desenvolvida com **React**, **TypeScript** e **Tailwind CSS**, projetada com uma abordagem *mobile-first*. Ele utiliza a API do **Google Gemini** para automatizar a categorização de produtos e sugerir ingredientes completos baseados em receitas.

---

![screenshot do app](./screenshot.png)

## ✨ Funcionalidades Principais

### 🧠 Inteligência Artificial (Gemini AI)
- **Categorização Automática:** Ao adicionar um item (ex: "Maçã"), a IA identifica automaticamente a categoria correta (Hortifruti).
- **AI Chef 👨‍🍳:** Digite o nome de um prato (ex: "Strogonoff") e a IA gera a lista completa de ingredientes necessários, validando se o prato existe.

### 📱 Experiência de Usuário (UX/UI)
- **Design Moderno:** Interface limpa, arredondada e fluida, inspirada nos melhores apps mobile.
- **Feedback Visual:** Animações suaves, Toasts de confirmação e loaders elegantes.
- **Gestão de Lista:**
  - **Edição Rápida:** Clique no item para corrigir nome ou alterar categoria.
  - **Cálculo Automático:** Insira Qtd. e Preço para ver o subtotal e o total estimado da compra em tempo real.
  - **Filtros:** Visualize apenas itens pendentes, concluídos ou todos.
- **Organização:**
  - **Categorias Colapsáveis:** Toque no título da categoria para focar apenas no setor do mercado que você está.
  - **Totais por Setor:** Veja quanto está gastando especificamente em cada categoria.
- **Utilitários:**
  - **Copiar para WhatsApp:** Gera um texto formatado e organizado para compartilhar.
  - **Desfazer Exclusão:** Apagou sem querer? Você tem alguns segundos para desfazer.
  - **Persistência:** Seus dados são salvos automaticamente no navegador.

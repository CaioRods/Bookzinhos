<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:050608,35:17191D,70:454A52,100:9EA4AD&text=myBooks&fontColor=FFFFFF&fontSize=64&fontAlignY=38&desc=Rede%20social%20de%20leitura&descAlignY=58&descSize=20" alt="myBooks">

<img src="frontend/public/icon-1024.png" width="110" alt="Ícone do myBooks">

### Acervo compartilhado, leitor próprio, resenhas, perfis e feed de leitores

<p>
  <a href="https://bookzinhos.vercel.app"><img src="https://img.shields.io/badge/🌐%20Abrir%20o%20app-bookzinhos.vercel.app-2E5E3A?style=for-the-badge" alt="Abrir o app"></a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/SQLite%20%2F%20Turso-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite / Turso">
  <img src="https://img.shields.io/badge/Expo-Android-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo Android">
</p>

<a href="#-sobre">Sobre</a> •
<a href="#-funcionalidades">Funcionalidades</a> •
<a href="#%EF%B8%8F-arquitetura">Arquitetura</a> •
<a href="#-como-rodar">Como rodar</a> •
<a href="docs/DETALHES.md">Documentação completa</a>

</div>

---

## 📌 Sobre

O **myBooks** é uma rede social de leitura: um acervo de livros compartilhado, um leitor próprio, notas e resenhas públicas, perfis com seguidores e um feed do que a comunidade está lendo. Funciona no navegador e como app Android.

<!-- 📸 Coloque aqui um print da home e da página de um livro: ![myBooks](docs/print-home.png) -->

## ✨ Funcionalidades

**📚 Leitura**
- Leitor próprio com progresso, capítulos, temas e zoom, em rolagem contínua, página única ou modo livro
- Diário privado por livro, separado das resenhas públicas
- Biblioteca com busca, filtros por status e gênero, ordenação e visão em grade ou lista
- Importação de PDF e EPUB, com cadastro em lote e metadados

**👥 Comunidade**
- Nota de 1 a 5 estrelas e resenha pública, uma por leitor em cada livro
- Curtidas e respostas encadeadas, com marcação de spoiler
- Perfis públicos com bio, estante em destaque, lidos e favoritos
- Seguir leitores e feed com "tudo" ou "quem eu sigo"
- Chat privado com indicação de livros
- Rankings automáticos: **Mais lidos** e **Melhores avaliados**

**🎨 Visual**
- Livros desenhados em 3D, com capa, lombada e bloco de páginas
- Modo estante: um toque vira todos os livros de lado, mostrando só as lombadas
- A página de cada livro se tinge com a cor dominante da própria capa
- Banners e mural montados pelo painel Admin

## 🏗️ Arquitetura

```
Bookzinhos/
├── server/          → API Node/Express + SQLite (ou Turso): a fonte da verdade
├── frontend/        → web app (React + Vite + Tailwind)
├── AppWebView.tsx   → casca Expo/Android que abre o web app
└── scripts/         → cópia do build web, repovoamento e utilitários
```

Tudo o que aparece no app mora no servidor. Não existe estado só local: uma resenha, um banner ou um livro novo aparece para todos os leitores na próxima carga da tela.

## 🚀 Como rodar

```bash
npm run dev:server   # API em http://localhost:3001
npm run dev:web      # app em http://localhost:5173
# ou os dois de uma vez:
npm run dev
```

Antes de subir mudanças: `npm run typecheck --prefix frontend`.

Qualquer pessoa cria a própria conta pela tela de entrada, e não há senhas padrão no código. Numa instalação nova, `ADMIN_INITIAL_PASSWORD` cria a primeira conta Admin (remova a variável depois do primeiro boot). Detalhes em [ADMIN.md](ADMIN.md).

> ⚖️ Para conteúdo público, use apenas livros com permissão de distribuição.

📖 Integrações, formatos offline, EPUB, deploy e observações de produto em **[docs/DETALHES.md](docs/DETALHES.md)**.

---

<div align="center">

### 👨‍💻 Autor

**Desenvolvido por [Caio Victor Rodrigues](https://github.com/CaioRods)**
<br>
Estudante de Sistemas de Informação e ADS · CRdevs

<a href="https://github.com/CaioRods"><img src="https://img.shields.io/badge/GitHub-CaioRods-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub de Caio Rodrigues"></a>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=0:050608,35:17191D,70:454A52,100:9EA4AD" alt="">

</div>

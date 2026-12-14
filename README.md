# Diário de estudos

Um planner de estudos que roda direto no navegador, sem instalar nada e sem servidor. Você cadastra o que vai estudar no dia, registra o que estudou e acompanha o que precisa revisar. Os relatórios mostram como você está rendendo.

É feito em HTML, CSS e JavaScript puros, sem dependências, e pode ser instalado no celular como app (PWA), funcionando offline.

```
index.html             o app completo
manifest.webmanifest   nome, cores e ícones do app instalado
sw.js                  service worker: deixa o app funcionar offline
icons/                 ícones do app (Android, iPhone e navegador)
```

## Funcionalidades

**Planejamento**
- Estudos do dia, com nome do curso, assunto, data e horas previstas
- Agenda mensal com os cursos de cada dia
- Metas semanais de horas por curso
- Progresso por curso, a partir de uma lista de assuntos

**Durante o estudo**
- Cronômetro Pomodoro ajustável: 25/5, 45/15, 50/10 ou tempo personalizado, com pausa longa a cada N ciclos
- Modo rígido: o cronômetro pausa quando você sai da aba
- Medidor de foco: conta as saídas da aba, detecta inatividade e tem o botão “Me distraí” para anotar o motivo
- Lista “Para ver depois”, para guardar pensamentos soltos sem perder o ritmo
- Check-in de descanso: contador de pausas e aviso de muitas horas seguidas sem parar

**Ao terminar**
- Horas estudadas e horário em que você começou
- Questionário com perguntas que você mesmo escreve (múltipla escolha ou abertas)
- Humor e energia: cansado, normal ou focado
- Técnica Feynman: explicar o assunto com suas palavras
- “Entendi” ou “Preciso voltar”, que monta uma fila de revisão com datas

**Revisão**
- Fila de revisão
- Caderno de erros, com as perguntas que você errou para refazer
- Mapa mental por assunto, em formato de árvore

**Acompanhamento**
- Sequência de dias seguidos estudando
- Planta que cresce com as horas da semana e murcha se você parar
- Relatório do mês: horas por curso, evolução das notas e rendimento por período e por energia
- Relatório de foco: índice de foco, motivos de distração, minuto crítico e linha do tempo das sessões
- Mapa de calor do ano, no estilo do GitHub

**Personalização**
- Ligar e desligar cada função
- Nome do diário, cor de destaque e tema (claro, escuro ou automático)

## Como usar

1. Baixe o repositório e abra o `index.html` em qualquer navegador moderno.
2. Ou publique no GitHub Pages (abaixo) e use pelo link, inclusive no celular.

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub, por exemplo `diario-de-estudos`.
2. Envie os arquivos desta pasta:
   ```bash
   git init
   git add .
   git commit -m "Diário de estudos"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/diario-de-estudos.git
   git push -u origin main
   ```
3. No GitHub, abra **Settings › Pages**. Em **Source**, escolha **Deploy from a branch**, depois a branch `main` e a pasta `/ (root)`, e salve.
4. Em alguns minutos o app fica disponível em `https://SEU-USUARIO.github.io/diario-de-estudos/`.

## Instalar no celular (PWA)

O Diário de estudos é um **PWA**: depois de publicado no GitHub Pages (ou em qualquer site com HTTPS), dá para instalar no celular. Ele abre em tela cheia, como um app, e **funciona sem internet**.

- **Android (Chrome):** abra o link e toque em **Instalar app**, no topo do app. Outro caminho é o menu **⋮ › Instalar app**.
- **iPhone/iPad (Safari):** abra o link, toque em **Compartilhar** e depois em **Adicionar à Tela de Início**. O botão **Instalar app** do topo mostra esse passo a passo.

Como funciona offline:
- O `sw.js` (service worker) guarda os arquivos do app no aparelho na primeira visita. Depois disso, o app abre mesmo sem conexão.
- Os seus dados ficam no **IndexedDB** do aparelho, com uma cópia no localStorage, e são salvos na hora, com ou sem internet.
- Quando você publica uma versão nova, o app baixa a atualização na próxima vez que abrir com internet e avisa para recarregar.
- **Ao publicar uma versão nova, troque `VERSION` no `sw.js`** (por exemplo, `'v2'`) para limpar o cache antigo.

> A instalação e o modo offline só funcionam por `https://` (ou `localhost`). Abrindo o `index.html` direto do computador (`file://`), o app funciona, mas não dá para instalar.

## Onde ficam os dados

- Os dados ficam **no navegador de quem usa**, no IndexedDB, com uma cópia no localStorage. Nada é enviado para servidor nenhum.
- Cada navegador e cada aparelho tem os seus próprios dados.
- Use **Salvar backup** (em “Seus dados”) para baixar um `.json` com tudo. Use **Restaurar backup** para carregar esse arquivo em outro navegador ou aparelho.
- Limpar os dados do navegador apaga o diário. Faça backup de vez em quando.

## Tecnologias

- HTML, CSS e JavaScript, sem frameworks e sem etapa de build
- IndexedDB e localStorage para guardar os dados
- Service worker e Web App Manifest (PWA), para instalar e usar offline
- Page Visibility API para o medidor de foco
- Fonte [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (Google Fonts)

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).

> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

![WHATSAPP Bot Base por RTPySystems](https://raw.githubusercontent.com/RTPySystems/whatsapp-bot-base/main/assets/banner.png)

![Node.js 24 LTS · Baileys 7.0.0-rc14 · MIT · ESM](https://raw.githubusercontent.com/RTPySystems/whatsapp-bot-base/main/assets/badges.png)

# WhatsApp Bot Base

**A lean foundation to start off right — and organized to keep growing.**

An open project by [RTPySystems](https://github.com/RTPySystems), developer and creator of
[RTCloud](https://rtcloud.com.br). No giant files or hidden configuration: every part has its
place, from the first command to process shutdown.

[Get Started](#getting-started) · [Configuration](#configuration) · [Structure](#structure) · [RTCloud Deployment](#rtcloud-deployment) · [Operations](docs/OPERACAO.md)

## What's included

| Feature                     | How it works                                                                                                      |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Flexible authentication** | QR in the terminal or pairing code, with credentials persisted locally in a private directory.                    |
| **Responsible reconnection**| Exponential backoff with jitter, a cap on attempts, and stop conditions on logout, invalid session, or replaced connection. |
| **Protection from the start** | Anti-spam per sender, deduplication, a bounded queue, and groups disabled by default. No mass sending.           |
| **Quality and security**    | ESLint, Prettier, tests with `node:test`, CI configured, validated configuration, and logs without conversation content. |

![Fluxo: MENSAGEM → ANTI-SPAM → ROTEADOR → RESPOSTA](https://raw.githubusercontent.com/RTPySystems/whatsapp-bot-base/main/assets/architecture.png)

## Getting Started

**Requirements:** Node.js **24.17+ on the 24 LTS line**, npm, and an account on the bot platform.
Dependencies are pinned and the lockfile ships with the project. Download or clone this
repository, enter the folder, and run:

```bash
npm ci
cp .env.example .env
```

On Windows without Bash, copy `.env.example` to `.env` through File Explorer. Fill in the variables
before starting; **never commit the `.env` file**.

1. Read the notice about the unofficial API below. Use a dedicated number for testing, never a critical account.
2. Set `WHATSAPP_ENABLED=true` in `.env`. The default is not to connect.
3. For **QR**, keep `AUTH_MODE=qr`. Run `npm start` and scan the QR in **WhatsApp → Linked devices → Link a device**.
4. For **pairing**, use `AUTH_MODE=pairing` and `WHATSAPP
| `!ping`  | Confirma que o bot está online.  | Conversas permitidas |
| `!help`  | Mostra a lista de comandos.      | Conversas permitidas |
| `!about` | Apresenta o projeto e a RTCloud. | Conversas permitidas |

## Configuração

| Variável                 | Obrigatória     | Padrão           | Uso                                            |
| ------------------------ | --------------- | ---------------- | ---------------------------------------------- |
| `WHATSAPP_ENABLED`       | Sim             | `false`          | Defina `true` somente depois de ler os riscos. |
| `AUTH_MODE`              | Não             | `qr`             | `qr` ou `pairing`.                             |
| `WHATSAPP_PHONE`         | No modo pairing | —                | País + DDD + número, apenas dígitos, sem `+`.  |
| `SESSION_DIR`            | Não             | `./data/session` | Pasta privada em disco persistente.            |
| `COMMAND_PREFIX`         | Não             | `!`              | De 1 a 3 caracteres, sem espaços.              |
| `ALLOW_GROUPS`           | Não             | `false`          | Aceita comandos em grupos somente se `true`.   |
| `RATE_LIMIT_MAX`         | Não             | `4`              | Comandos por remetente por janela (1–100).     |
| `RATE_LIMIT_WINDOW_MS`   | Não             | `10000`          | Janela em milissegundos (1000–3600000).        |
| `RECONNECT_MAX_ATTEMPTS` | Não             | `8`              | Máximo de reconexões consecutivas (1–20).      |
| `LOG_LEVEL`              | Não             | `info`           | Nível de log da aplicação.                     |

O `.env` é carregado pelos scripts `npm start` e `npm run dev`. Na hospedagem, prefira variáveis
no painel. Valores inválidos interrompem a inicialização; nenhuma credencial é incluída na mensagem.

## Estrutura

```text
src/
├── auth/session.js          # adaptador de sessão local
├── commands/index.js        # catálogo de comandos
├── connection/              # lifecycle e política de reconexão
├── handlers/router.js       # parsing, deduplicação e anti-spam
├── lib/                     # logs, limites e shutdown
├── config.js
└── index.js
scripts/                     # smoke test sem ativar conexão
test/                        # socket simulado e persistência local
data/session/                # criada em runtime; nunca versionada
```

### Criar seu primeiro comando

Inclua uma entrada no `Map` de `src/commands/index.js`:

```js
['ola', {
  description: 'Enviar uma saudação',
  execute: async ({ reply }) => reply('Olá!'),
}],
```

O handler recebe `args`, `message`, `socket`, `reply` e `commands`. Evite efeitos colaterais sem confirmação, valide os argumentos e não envie dados pessoais ao console. O roteador aceita texto simples e texto estendido; mídias e comandos em legendas não são processados nesta base.

## Deploy na RTCloud

A [RTCloud](https://rtcloud.com.br) hospeda bots, sites e APIs. O projeto não depende de SDK
proprietário: funciona também em qualquer ambiente compatível com Node.js 24.

1. Valide localmente: `npm run lint && npm test && npm run test:startup`.
2. Envie o código por **GitHub ou ZIP** no fluxo de deploy de bot. Exclua `node_modules`, `.git`, `.env` e sessões do pacote.
3. Selecione **Node.js 24**, instale com `npm ci --omit=dev` e use `npm start` como comando de execução (entrada: `src/index.js`).
4. Cadastre as variáveis da tabela no painel. Nunca coloque tokens no README ou no arquivo de entrada.
5. Abra o console, confira a mensagem de conexão e teste um comando. Esta base é um **worker/bot**, não um site HTTP; não expõe porta pública.

Confira as opções atuais na [documentação da RTCloud](https://docs.rtcloud.com.br).

**WhatsApp exige disco persistente e uma única instância.** Configure `SESSION_DIR` no volume antes de autenticar; não substitua a pasta a cada deploy. Restrinja o acesso ao console durante QR/pareamento. Leia os limites do adaptador abaixo antes de colocar em produção.

### Usar Docker

```bash
docker build -t whatsapp-bot-base .
docker run --rm --init --env-file .env \
  --mount source=rtbot-whatsapp-data,target=/app/data \
  whatsapp-bot-base
```

A imagem usa usuário sem privilégios, instala apenas dependências de produção e trata `SIGTERM`.
Não copie segredos para dentro da imagem. O Dockerfile é uma alternativa ao runtime Node da hospedagem.

## Desenvolvimento e verificação

```bash
npm run dev           # reinicia ao salvar
npm run lint          # ESLint
npm run format:check  # Prettier sem alterar arquivos
npm test              # testes unitários e de integração simulada
npm run test:startup  # valida saída segura sem credenciais
```

Para formatar, use `npm run format`. O workflow em `.github/workflows/ci.yml` executa instalação,
lint, formatação, testes e smoke test em cada push ou pull request. A CI está **configurada**;
a execução na plataforma depende da publicação do repositório.

## Limites e cuidados

**Baileys é uma API não oficial.** Este projeto não é afiliado ao WhatsApp ou à Meta. Mudanças do serviço podem quebrar o bot ou restringir a conta. Anti-spam não elimina o risco de bloqueio. Para atendimento empresarial crítico, avalie a [WhatsApp Business Platform oficial](https://developers.facebook.com/docs/whatsapp/).

A versão fixada é **7.0.0-rc14**, um release candidate: atualizações exigem revisão das notas de versão e testes. O adaptador `useMultiFileAuthState` é adequado a desenvolvimento e uma instância pequena; a própria documentação do Baileys **não o recomenda para produção**. Antes de operar um serviço crítico, implemente um `AuthenticationState` com armazenamento transacional, controle de acesso e backup criptografado. O adaptador está isolado em `src/auth/session.js` para facilitar a troca.

A deduplicação e os limites são locais ao processo e se perdem no reinício. Uma nova sessão conectada com outra conta pode exigir reautenticação manual. Grupos são opt-in e o identificador do remetente pode ser LID, não telefone. A base não resolve aliases PN/LID; eles podem ter contadores distintos. Não há leitura de histórico, disparos em massa, scraping ou promessa de entrega garantida.

Logs são JSON para o console, sem gravar mensagens de usuários. A aplicação omite URL, mensagem
e stack dos erros de bibliotecas para evitar vazamento de credenciais; o tipo do erro permanece
para diagnóstico. Durante a operação, use os códigos e o contexto seguro do evento. `SIGINT` e
`SIGTERM` iniciam um encerramento com prazo de 10 segundos. Falhas fatais encerram com código 1.

## Contribuir e licença

Melhorias são bem-vindas. Veja [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir um PR.
Licença [MIT](LICENSE) — você pode estudar, adaptar e usar comercialmente, mantendo o aviso da licença.

### Referências técnicas

[Conexão e pareamento](https://baileys.wiki/authentication/pairing-code) · [Persistência e limites do auth state](https://baileys.wiki/authentication/session-management) · [Baileys](https://github.com/WhiskeySockets/Baileys)

---

**RTPySystems** · Projetos com propósito, código com estrutura.  
[Perfil](https://github.com/RTPySystems) · [RTCloud](https://rtcloud.com.br) · [Documentação](https://docs.rtcloud.com.br)


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)

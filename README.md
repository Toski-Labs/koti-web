# Koti — site

Site do Koti, o app da Toski Labs para casal ou quem divide casa organizar listas, tarefas e contas: apresentação do app, suporte e política de privacidade, em português e inglês.

No ar em **https://koti.toski-labs.com.br**

## Stack

- [Astro 7](https://astro.build) + TypeScript (strict), site 100% estático
- Tailwind CSS 4 (via `@tailwindcss/vite`)
- [Toski DS](https://toski-labs.github.io/toski-ds/) (`@toski-labs/ds`, tema Koti): tokens, ícones e componentes React renderizados só no build, sem JavaScript no navegador
- Fonte Outfit servida pelo próprio site (`@fontsource-variable/outfit`)
- Firebase Hosting (plano Spark), projeto `toski-labs`, site `koti-toskilabs` (target `koti`)

Sem cookies e sem analytics.

## Rodando

Precisa de Node 22.12 ou mais novo.

| Comando           | O que faz                                                    |
| :---------------- | :----------------------------------------------------------- |
| `npm install`     | Instala as dependências                                      |
| `npm run dev`     | Servidor local em `localhost:4321`                           |
| `npm run build`   | Gera o site em `dist/` (antes, gera ícones e cards OG do DS) |
| `npm run preview` | Abre o `dist/` localmente, igual ao publicado                |
| `npm run ci`      | Todas as checagens que precisam passar antes de um PR        |
| `npm run deploy`  | Gera o site e publica no Firebase Hosting                    |

`npm run ci` roda `astro check`, build, `check:csp` (sem `style=` inline, hashes da CSP), `check:seo`, `check:links`, `check:jsonld`, axe e Lighthouse CI. Na primeira vez: `npx playwright install chromium`.

## Publicando

O deploy é manual; o CI do GitHub só roda as checagens no PR.

```sh
npm run deploy  # npm run build && firebase deploy --only hosting:koti
```

A primeira vez: `npm install -g firebase-tools` e `firebase login`. O target fica no `.firebaserc`; cache e URLs limpas ficam no `firebase.json`.

## Páginas

Português:

- https://koti.toski-labs.com.br
- https://koti.toski-labs.com.br/suporte
- https://koti.toski-labs.com.br/privacidade

Inglês:

- https://koti.toski-labs.com.br/en
- https://koti.toski-labs.com.br/en/support
- https://koti.toski-labs.com.br/en/privacy

A 404 é bilíngue e fica fora do sitemap. O `koti-toskilabs.web.app` responde as mesmas páginas, mas o endereço oficial é o `koti.toski-labs.com.br`.

## App Store

Os endereços que vão no App Store Connect. Não mudar estas rotas depois de cadastradas.

| Campo                   | Português                                     | Inglês                                       |
| :---------------------- | :-------------------------------------------- | :------------------------------------------- |
| Política de privacidade | https://koti.toski-labs.com.br/privacidade    | https://koti.toski-labs.com.br/en/privacy    |
| Suporte                 | https://koti.toski-labs.com.br/suporte        | https://koti.toski-labs.com.br/en/support    |

## Sites da Toski Labs

- Toski Labs: https://toski-labs.com.br
- Pawta: https://pawta.toski-labs.com.br
- Koti: https://koti.toski-labs.com.br

Plano, decisões e pendências do site: [`docs/PLANO.md`](docs/PLANO.md).

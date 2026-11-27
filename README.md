# Ink Sara Deyse — Case Study

> PWA para gestão de um estúdio de tatuagem: agenda, clientes, estoque, materiais, receitas e fluxo financeiro em um só lugar. O código-fonte está em repositório privado; aqui estão o problema, as decisões e as evidências.

![Painel do estúdio](docs/dashboard-desktop.png)

## Resumo

| | |
|---|---|
| **Papel** | Desenvolvedor full stack / front-end (modelo de domínio + produto) |
| **Período** | 2026 · 22 commits · último em 22/09/2026 |
| **Stack** | React 19, TypeScript, Vite 6, Tailwind 4, Firebase Auth/Firestore, PWA |
| **Testes** | `node:test` com tsx, `tsc --noEmit`, `pnpm check` |
| **Observabilidade** | Vercel Analytics e Speed Insights |
| **Domínio** | Agenda, clientes, estoque, receitas, catálogo de materiais e parcelamentos |

## O problema

Um estúdio de tatuagem precisa conciliar agenda de atendimentos, consumo de materiais, custo de insumos, receitas e parcelamentos — geralmente em planilhas e anotações soltas. A aplicação modelo esse negócio diretamente no domínio, em vez de ser um CRUD genérico.

## O que foi entregue

- **Dashboard financeiro:** valor em estoque, itens em alerta, atendimentos do mês, receita, resultado, lucro líquido, margem operacional e receita por hora.
- **Agenda e atendimentos** com duração em formato `H:MM`, máscaras brasileiras de data/telefone e registro de despesas/compras.
- **Gestão de clientes** com histórico e vínculo com atendimentos.
- **Estoque com custo ponderado por lote**, unidades extras (`gramas`, `metros`) e ajuste manual.
- **Receitas reutilizáveis** ("material sets") com snapshot e limite de itens alinhado às regras do Firestore.
- **Importação externa de JSON** com contratos testados.
- **Planos de parcelamento em dinheiro** e **PWA** com branding próprio, manifest e ícones.

## Arquitetura

| Camada | Decisão | Por quê |
|---|---|---|
| Interface | React 19 + Vite + Tailwind 4 | Renderização rápida e tema visual consistente com a identidade do estúdio |
| Domínio | Módulos puros em `src/domain/` (`studio-domain`, `appointment-draft`, `external-import`) | Regras de negócio testáveis sem depender da UI ou do Firebase |
| Persistência | Firebase Auth + Firestore, com regras versionadas | Sincronização em tempo real e controle de acesso por usuário |
| Offline | PWA com service worker e assets de branding | Uso em estúdio, inclusive com conexão instável |
| Qualidade | `pnpm check` = lint + testes + build | Um comando para validar a mudança antes do commit |

## Testes e contratos

A suíte cobre os pontos onde o domínio é mais frágil:

- `payments.test.ts` — parcelamentos e cálculo de receita.
- `appointment-draft.test.ts` — rascunho de agendamento e duração `H:MM`.
- `studio-domain.test.ts` — regras de estoque e indicadores.
- `external-import.test.ts` — contrato de importação JSON.
- `formatters.test.ts` — máscaras e formatação pt-BR.
- `firestore-contract.test.ts` — alinhamento entre código e regras do Firestore.
- `pwa-assets.test.ts` — presença de manifest, ícones e branding.

## Decisões que valem destaque

1. **Domínio separado da interface:** as regras de custo e agendamento vivem em módulos puros, o que permitiu testar cálculo de custo ponderado sem subir o app.
2. **Regras do Firestore como contrato:** limites de itens e snapshots de receita são validados por teste, evitando divergência entre cliente e servidor.
3. **Máscaras e formatação pt-BR tratadas como produto**, não como detalhe — telefone, moeda e duração afetam diretamente a operação do estúdio.
4. **PWA com identidade visual própria**, incluindo `social-preview`, favicon e ícones maskable.

## Evidências

<table>
  <tr>
    <td><img src="docs/dashboard-desktop.png" width="100%" alt="Painel do estúdio"></td>
    <td><img src="docs/social-preview.png" width="100%" alt="Preview social do PWA"></td>
  </tr>
</table>

## Números

| Métrica | Valor |
|---|---|
| Commits | 22 |
| Última entrega | 22/09/2026 |
| Testes de domínio/contrato | 7 arquivos |
| Stack principal | React 19, TypeScript, Firebase, PWA |

## Sobre o código

O repositório original é privado por envolver dados e regras de um negócio real em operação. Este case study mostra o que pode ser compartilhado com segurança: modelagem, decisões, contratos e interface.

**Autor:** Lucas Ries · [LinkedIn](https://www.linkedin.com/in/lucas-ries/) · [GitHub](https://github.com/LucasRies)

# AGENTS.md — TacoFit Engineering Constitution

## 1. Visão Geral e Arquitetura do Sistema
**TacoFit** é um Progressive Web App (PWA) Offline-First que centraliza planejamento de dieta (baseado na Tabela TACO), gestão de treinos/cardio e lista de compras automatizada, utilizando uma arquitetura de **IA Híbrida (Determinístico + Generativo)**.

### Stack Tecnológica
- **Frontend (PWA):** React + TypeScript (Strict) + Tailwind CSS + Vite (`vite-plugin-pwa`) + TanStack Query + Dexie.js (IndexedDB) + Zod.
- **Backend (API REST):** Laravel 11+ (PHP 8.3+) + PostgreSQL + Laravel Sanctum (Auth) + PHPStan / Larastan (Level Max) + Pest PHP (Testes).
- **Camada de IA:** SDK/Client oficial de LLM com *Structured Outputs* (JSON Schema estrito).

### Estrutura de Repositório
```text
tacofit/
├── AGENTS.md                  # Constituição técnica do projeto
├── .agents/skills/            # Skills de engenharia (PRD, TDD, Grill-me, Architecture)
├── docs/
│   ├── vision.md              # Escopo macro do produto
│   ├── PRD.md                 # Requisitos funcionais e regras de negócio
│   └── backlog/               # Tickets em fatiamento vertical (TACO-XX.md)
├── backend/                   # API Laravel (PHP 8.3+)
│   ├── app/Domain/            # Regras de negócio puras, Value Objects, Calculadoras
│   ├── app/Http/              # Controllers finos, FormRequests, API Resources
│   ├── database/migrations/   # Schema PostgreSQL
│   └── tests/                 # Pest PHP (Unit & Feature)
└── frontend/                  # PWA React + TypeScript
    ├── src/domain/            # Cálculos locais de preview, tipos e schemas Zod
    ├── src/offline/           # IndexedDB (Dexie), fila de sincronização e Service Worker
    └── src/ui/                # Componentes React e páginas mobile-first
```

---

## 2. Invariantes Arquiteturais (Regras Inegociáveis)

### Regra 1: IA Híbrida (Determinístico vs. Generativo)
- **NUNCA** delegue cálculos matemáticos (TMB, gasto calórico, divisão de macros, fator de cocção, conversão de medidas ou agregação de compras) a um LLM.
- O LLM atua **exclusivamente** na camada semântica: sugerir substituições ou combinações de refeições selecionando `food_id` e `measure_id` reais enviados pelo backend.
- Todo cálculo nutricional e de conversão deve ser implementado como **código determinístico puro**, coberto por testes unitários exaustivos.

### Regra 2: Sincronização de Contratos (PHP <-> TypeScript)
- Nenhuma alteração de payload de API pode ser feita apenas de um lado.
- Sempre que um `API Resource` ou `FormRequest` for alterado no Laravel, os schemas **Zod** e tipos TypeScript correspondentes no `frontend/` devem ser atualizados no mesmo ticket (ou sincronizados via geração de tipos).

### Regra 3: Preview Instantâneo vs. Fonte da Verdade
- **Frontend:** Realiza cálculos simples de soma em tempo real (calorias e macros da refeição em edição) localmente em TypeScript para resposta instantânea na interface (0ms de rede).
- **Backend:** É a única fonte da verdade para persistência, ajuste dinâmico de meta por treino, aplicação de fatores de cocção (cru vs. cozido) e agregação da lista de compras.

### Regra 4: Offline-First & Idempotência
- Checklist de supermercado e registro de séries/cargas de treino devem gravar primeiro no `IndexedDB` (UI otimista) e enfileirar mutações para sincronização quando online.
- Endpoints de sincronização no Laravel devem ser **idempotentes** (usando UUIDs gerados no cliente ou controle de versão/timestamp) para evitar duplicidade em conexões móveis instáveis.

---

## 3. Padrões de Código e Tipagem

### Backend (PHP 8.3+ / Laravel)
- **`declare(strict_types=1);`** obrigatório na primeira linha de todo arquivo `.php`.
- **Domínio Isolado (`app/Domain/`):** Classes de cálculo nutricional, conversão de unidades e geração de lista de compras **não podem depender de Eloquent Models ou Request HTTP**. Recebem DTOs/Value Objects imutáveis (`readonly class`) e retornam DTOs imutáveis.
- **Value Objects para Unidades:** Evite passar `float` solto entre métodos de cálculo. Encapsule unidades críticas (ex.: `Grams`, `RawGrams`, `CookedGrams`, `Kilocalories`) ou nomeie parâmetros explicitamente para impedir erro entre peso cru e peso preparado.
- **Controllers Finos:** Controllers apenas validam entrada via `FormRequest`, chamam uma Action/Service do Domínio e retornam um `JsonResource`.
- **Linguagem Ubíqua:** Mantenha consistência estrita nos nomes de domínio entre código, banco e documentação (`Food`, `HouseholdMeasure`, `CookingFactor`, `MealPlan`, `ShoppingListItem`, `WorkoutSession`).

### Frontend (TypeScript / React)
- `strict: true` e `noUncheckedIndexedAccess: true` no `tsconfig.json`.
- **Zero `any` e zero type assertions (`as`)** sem validação em runtime via **Zod** nas fronteiras de API e armazenamento local (`IndexedDB`).
- **Discriminated Unions:** Use união discriminada para modelar estados de UI e sincronização (ex.: `type SyncStatus = { status: 'synced' } | { status: 'pending'; queuedAt: string } | { status: 'error'; reason: string }`).

---

## 4. Protocolo de Desenvolvimento (TDD & Vertical Slices)

1. **Vertical Slices (Fatiamento Vertical):** Construa funcionalidades de ponta a ponta (Migration -> Domínio + Teste -> Endpoint API -> UI PWA) em fatias pequenas e entregáveis. Nunca crie tickets puramente horizontais ("criar todas as tabelas").
2. **Ciclo TDD Obrigatório (Red-Green-Refactor):**
   - Antes de implementar qualquer regra de negócio em `app/Domain/` ou `frontend/src/domain/`, escreva primeiro o teste unitário (Pest PHP ou Vitest) descrevendo o comportamento esperado e os casos de borda.
   - Confirme que o teste falha pelo motivo certo (*Red*).
   - Escreva a implementação mínima para passar (*Green*).
   - Refatore eliminando duplicação e mantendo módulos profundos com interfaces simples (*Refactor*).
3. **Casos de Borda Obrigatórios em Testes:**
   - Alimento sem medida caseira cadastrada (fallback para gramas/ml).
   - Fator de cocção ausente ou igual a `1.0`.
   - Arredondamento de embalagens de mercado (`ceil`) vs. peso líquido necessário.
   - Divisão por zero em metas calóricas ou porções vazias.

---

## 5. Definition of Done (Verificação Obrigatória)

Nenhum ticket pode ser marcado como concluído sem que todos os comandos abaixo executem com código de saída `0`:

### Backend (`backend/`)
- `./vendor/bin/phpstan analyse` (análise estática sem erros)
- `./vendor/bin/pest` (todos os testes unitários e de feature passando)
- `./vendor/bin/pint --test` (formatação PSR-12 / Laravel Pint validada)

### Frontend (`frontend/`)
- `npm run typecheck` (`tsc --noEmit` sem erros)
- `npm run test` (testes unitários Vitest passando)
- `npm run lint` (ESLint sem erros)
- `npm run build` (build PWA e geração de Service Worker sem falhas)
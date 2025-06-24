# 📄 Assets - AKCondinoO - Sims - Stats

**Local:** `Assets/AKCondinoO/Sims/Stats/SimObject.Stats.cs`

## 🧭 Visão Geral
Este arquivo ainda está sendo desenvolvido e pode sofrer grandes mudanças.

O sistema de atributos define os valores estatísticos base e derivados dos Sims, como "habilidades cognitivas", "físicas" e "sociais". Ele é estruturado para ser modular, escalável e persistente, permitindo que atributos sejam salvos, carregados e modificados em tempo real (como por efeitos de buffs, crescimento, etc.)

## 🧩 Componentes Presentes no Arquivo

### 🔹 SimObject
- Contém uma instância de `Stats` (atributos ativos) e `PersistentStats` (dados salvos em arquivo).
- Métodos principais:
  - `RenewStats()` e `ReleaseStats()` controlam o ciclo de vida de `Stats`.

### 🔹 Stats
- Classe `partial`, herdável e extensível para novas subclasses.
- Armazena os atributos reais do Sim como campos internos, geralmente com sufixo `_value`.
- Responsável por:
  - Gerar atributos (`Generate()`)
  - Resetar atributos (`OnReset()`)
  - Inicializar a partir de dados persistentes (`InitFrom()`)
  - Reagir a efeitos externos como buffs (`OnAppliedSkillBuff()` / `OnUnappliedSkillBuff()`)

#### 🧠 Exemplo de atributos resetados por padrão:
```csharp
bodily_kinesthetic_value  =0f;
interpersonal_value       =0f;
intrapersonal_value       =0f;
linguistic_value          =0f;
logical_mathematical_value=0f;
musical_value             =0f;
naturalistic_value        =0f;
spatial_value             =0f;
luck_value                =0f;
```

### 🔹 PersistentStats
- Estrutura que representa o estado serializado dos atributos.
- Contém três listas tipadas:
  - `statsFloats`, `statsInts`, `statsBools`
- Cada item guarda:
  - `Type simStatsType`: tipo onde o atributo foi declarado
  - `string fieldName`: nome do campo
  - `T fieldValue`: valor (float/int/bool)
- Métodos principais:
  - `UpdateData(simObject)`: coleta dados dos campos usando reflexão
  - `ToString()` / `Parse()`: serialização customizada para salvar/recuperar

## 🔄 Serialização e Performance
- Campos são localizados via `Reflection` com `BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance`.
- Nomes de campos são filtrados por sufixo (`_value`, `_stats`).
- Pools são utilizados para `StringBuilder`, listas e buffers de parsing (evitando GC excessivo).
- A serialização é manual para ter controle total sobre formato e robustez contra mudanças futuras.

## 📦 Como adicionar um novo atributo
1. Crie um novo campo em uma subclasse de `Stats`, usando os sufixos padrão:
```csharp
internal float resilience_value=0f;
```
2. O sistema de reflexão o identificará automaticamente na próxima chamada de `UpdateData()`.
3. Ele será incluído em `PersistentStats` para save/load.

## 🛠️ Notas Técnicas
- O sistema aceita apenas campos do tipo `float`, `int`, e `bool` por enquanto.
- Evite renomear campos existentes em `Stats` após saves existentes.
- Modificações nos valores ("Set") devem sinalizar `pendingRefresh=true`, para que os valores sejam atualizados e sincronizados ao serem lidos ("Get").

## 📚 Integrações
- **Skill Buffs**: buffs aplicados a `Stats` devem alterar os valores de maneira controlada.
- **AI, Combate e Progressão**: os valores em `Stats` influenciam diretamente comportamentos e interações em outras partes do jogo.

---

✍️ _Gerado em colaboração entre Arthur Kenichi Condino Odaguiri e ChatGPT (OpenAI), Junho de 2025._

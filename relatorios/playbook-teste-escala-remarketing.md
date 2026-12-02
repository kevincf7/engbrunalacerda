# Playbook — teste de criativos, escala e remarketing final

Fonte: transcrição de mentoria de tráfego (lançamento pago / venda de ingressos), resumida em 2026-12-02.
Os valores citados (CPA 47 / 67, checkout 60%) são do exemplo da conversa: troque pelos números de
cada conta.

---

## 1. Teste de criativos: a "métrica de ouro"

**Ideia:** não matar um criativo cedo só porque gastou e ainda não vendeu. Antes, compare o funil
dele com o funil médio dos criativos que **já vendem**.

### 1.1 Montar o benchmark (fazer uma vez, atualizar sempre)

Quando já houver 2–3 criativos vendendo e cerca de 30 vendas somadas, calcule com os dados deles:

| Métrica de referência | Como calcular | Valor da conta |
|---|---|---|
| Cliques por venda | cliques no link ÷ compras | ___ |
| Initiate checkout (IC) por venda | ICs ÷ compras | ___ |
| Cliques por IC | cliques no link ÷ ICs | ___ |
| Custo por IC | gasto ÷ ICs | ___ |
| CPA real (média) | gasto ÷ compras | ___ |
| **CPA teto de teste** | o máximo que aceitamos gastar num criativo novo sem venda | ___ |

No exemplo: a meta de CPA era 67, mas o teto do teste era **47**. Gastou mais que o teto num
criativo de teste sem venda = dinheiro queimado.

### 1.2 Regra de corte do criativo em teste

1. **Primeiro parâmetro: CPA.** Vendeu dentro do teto → segue.
2. **Ainda não vendeu e gastou ~50% do teto** (ex.: R$ 30 de R$ 47): **não matar por reflexo**.
   Olhe cliques e ICs:
   - cliques e IC **dentro do benchmark** (ex.: 20 cliques e 1 IC) → deixa gastar até o teto;
     tem chance real de vender e pode virar campeão.
   - cliques/IC **bem abaixo do benchmark** → pode cortar antes.
3. **Bateu o teto (ex.: 47) sem nenhuma venda → mata.**

### 1.3 Criativo ruim ou página/checkout ruim?

Antes de culpar o criativo, olhe o funil da **conta inteira**:

- Benchmark citado: **checkout → compra acima de 60%**. Na conta do exemplo estava em 39% =
  problema no checkout, não nos criativos.
- Ação sugerida no exemplo: testar um **checkout limpo** (sem banner e sem distrações).
- Se todos os criativos travam no mesmo passo do funil, o problema é da página/checkout.

**Olhar o funil de um criativo isolado** (cliques → IC → compra) faz mais sentido nas
**ramificações de criativos validados**: mesma copy e mesma ideia em outro formato (vídeo virando
carrossel, por exemplo). Como a mensagem já vende, se a ramificação foge muito das métricas de
checkout da original, corte; não vale insistir.

---

## 2. Escala

### 2.1 ROAS para escalar em lançamento pago

- Não exigir ROAS 2,5 (isso é mentalidade de perpétuo).
- Em lançamento pago, criativo com **ROAS de 1,5–2,0 já está validado para escalar**. Criativo de
  lançamento morre rápido; são poucos os que duram.
- ROAS de 1,4 não é motivo, sozinho, para não escalar.

> Para produto perpétuo, defina um ROAS mínimo próprio. Esta regra vale para lançamento pago.

### 2.2 Reforçar a campanha com outros campeões

1. Comece a escalar a campanha que está vendendo.
2. Se depois de **~24h escalando** o resultado cair ou estagnar, **coloque 2–3 outros criativos
   campeões dentro dessa mesma campanha**.
3. A partir daí, avalie pelo **ROAS da campanha**, não pelo ROAS de cada criativo.

Exemplo da conversa: uma campanha com ROAS 1,2–1,4 foi para 2,0 no dia seguinte depois de receber
mais 2–3 campeões.

---

## 3. Remarketing de reta final (últimos ~7 dias antes do evento)

Objetivo: vender ingressos para o público mais quente, **excluindo quem já comprou**. Segundo a
mentoria, é uma das campanhas que mais vendem.

### Campanha 1: CBO de remarketing (sempre rodar)

- **Orçamento:** CBO.
- **Conjunto único com combo de públicos:**
  - PageView (visitou a página)
  - InitiateCheckout
  - Assistiu 50% dos **melhores vídeos do perfil**
  - Assistiu 50% dos **criativos que mais venderam ingressos**
  - (opcional) o público de envolvimento que mais vende (sai da campanha 2)
- **Exclusão:** compradores (público de Purchase / lista de compradores).
- **Criativos:** narrativa **diferente** dos campeões de captação. Copy focada em **escassez do
  evento** (últimos ingressos, faltam X dias, virada de lote). Formatos: imagem, carrossel e vídeo.
- Se a estratégia do lançamento for **100% público frio**, rode só esta campanha, sem público de
  envolvimento.

### Campanha 2: ABO de descoberta do envolvimento (opcional)

Use quando quiser colocar público quente de envolvimento e não souber qual janela vende mais.

- **Orçamento:** ABO, **um conjunto por janela de envolvimento** (IG/FB):
  3, 7, 14, 21, 30, 45, 60, 90, 180 e 365 dias (na transcrição aparece "360"; o máximo da Meta é 365).
- **Criativos:** os mesmos da campanha 1.
- **Exclusão:** compradores.
- **Duração da leitura:** 24–72h. Depois, pegue a(s) janela(s) que mais venderam e **adicione na
  campanha 1** para turbiná-la.

---

## 4. Checklist para aplicar nas nossas campanhas (OneClick)

- [ ] Para cada conta: preencher a tabela de benchmark (1.1) com os criativos que já vendem e
      definir o **CPA teto de teste**. Guardar o resultado em `relatorios/`.
- [ ] Antes de pausar um criativo em teste, conferir cliques e IC contra o benchmark (1.2).
- [ ] Conferir a taxa **checkout → compra** da conta. Se estiver abaixo de ~60%, abrir teste de
      checkout limpo antes de trocar criativos.
- [ ] Em lançamento pago, aceitar escalar com ROAS ≥ 1,5. Se a escala estagnar em 24h, colocar
      mais campeões na campanha e julgar pelo ROAS da campanha.
- [ ] D-7 do evento: criar os públicos personalizados (PageView, IC, vídeo 50% dos melhores
      vídeos/criativos, compradores para exclusão e, se for usar a campanha 2, envolvimento por
      janela). Confira se já existem com `listAdAccountAudiencesFromMeta`. Se não existirem,
      crie no Gerenciador de Anúncios.
- [ ] D-7: subir a campanha 1 (CBO) com criativos de escassez em imagem, carrossel e vídeo; e, se
      fizer sentido, a campanha 2 (ABO por janela).
- [ ] Em todas: usar os 4 posicionamentos do Instagram (`stream`, `profile_feed`, `reels`,
      `story`) e recolocá-los com `updateAdSet` se o OneClick os remover (regra do `CLAUDE.md`).
- [ ] Registrar cada campanha criada em `campanhas/AAAA-MM-DD-nome.md`.

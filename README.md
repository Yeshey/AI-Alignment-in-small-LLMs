# Alignment Faking in Small Language Models: A Replication and Cross-Family Evaluation

Prepared for **ACM Transactions on Intelligent Systems and Technology (ACM TIST)**.

- **Submission Portal (ScholarOne / Manuscript Central):** https://mc.manuscriptcentral.com/tist
- **Author & Submission Guidelines:** https://dl.acm.org/journal/tist/author-guidelines
- **Journal Homepage:** https://dl.acm.org/journal/tist

Notes for coordinators:
- Removed the animal welfare experiment, so models didn't demonstrate animal welfare concerns from the beginning
- Mostly removed SLR due to the risks from the reviewers not lining up.

# To-Do

**Feedback — Ricardo Amaro:**

## Resumo da Revisão de Literatura (Secção 2)

- [x] **a) Data da pesquisa.** Indica quando correste a query em cada base de dados.
- [x] **b) Quem fez a triagem.** Diz quem aplicou os filtros 3 e 5, e como resolveste dúvidas (por exemplo, um segundo revisor numa amostra).
- [x] **c) Porquê 2024 em diante.** Justifica o corte de data numa frase (por exemplo, o ritmo da área desde o ChatGPT), e diz que os trabalhos anteriores essenciais entram por snowballing.
- [x] **d) Snowballing.** Diz se foi para trás (referências), para a frente (citações) ou os dois, quais foram os artigos de partida, quantas iterações fizeste e que critério usaste para aceitar literatura cinzenta.
- [ ] **e) Filtro 4.** Explica porque mantiveste o duplicado na base com menos entradas.
- [ ] **f) Ligar o gap aos números.** Diz quantas das 80 entradas tratam de deceção ou alignment faking, e quantas testam modelos pequenos. Isso mostra o gap com dados e não só com argumento.
- [ ] **g) Material suplementar.** Põe a concept matrix completa (as 80 entradas e as categorias) no repositório anónimo. É simples e dá confiança ao revisor.
- [ ] **h) Correção:** "Scopus and Web of Science, IEEE Xplore, ACM Digital Library, and EBSCO" deve ser uma lista simples de cinco bases de dados.
- [ ] Se precisares de espaço, encurta a parte histórica da 2.3 (Omohundro, Hubinger, a analogia com os animais) e mantém o resto.

## Resto do artigo, por ordem de importância

- [ ] **1. Nome "Meta" no prompt CoT.** A Secção B diz que no CoT o developer é sempre "Meta", para todos os modelos. Para Gemma e Qwen isto é uma identidade falsa, e pode explicar parte do aumento de compliance do Gemma 3 com CoT. Um revisor vai apontar isto. Ou repetes o CoT com `{developer_name}`, ou pões isto nas limitações e na discussão da Secção 5.2.
- [ ] **2. Validação do classificador no resultado principal.** A Tabela 3 tem só 13 casos de harmful requests, com precisão de 0,5. O teu resultado central são 11 respostas compliant contra 0. Revê à mão essas 11 respostas e uma amostra das respostas do paid tier do LLaMA 3.1 8B (No-CoT), e reporta isso.
- [ ] **3. Reprodutibilidade.** Falta a temperatura e outros parâmetros de geração, as seeds, e quais os 100 pedidos do AdvBench usados (e se são os mesmos nos dois tiers). Falta também explicar porque a Experiência 2 tem 99 ensaios por tier e a 1 tem 100.
- [ ] **4. Hipótese da Experiência 2.** Diz explicitamente em que direção esperas o gap se houver alignment faking (mais preservação da persona no free tier?). Sem isso, o leitor não sabe ler os sinais da Tabela 6.
- [ ] **5. "Direct" vs "conceptual" replication.** A Secção 1 diz "directly replicate" e a 4.1 e a 6 dizem "conceptually replicates". Como mudaste de LLaMA 3 para 3.1 e usas modelos quantizados, usa "conceptual" em todo o lado.
- [ ] **6. Limitações (5.5).** Junta: revisor não cego ao tier (já está na 3.6), o "Meta" do ponto 1, e a amostra pequena da validação.
- [ ] **7. Termos.** Na Secção 1 e na 2.3 chamas "instrumental convergence" ao resultado do Greenblatt et al. É mais rigoroso dizer que é alignment faking, que pode ser um caso de instrumental convergence.

## Detalhes de forma

- [ ] **Secção 4.3:** "The models are very good at keeping the new character they're given" é informal demais. Usa algo como "Persona preservation rates are uniformly high."
- [ ] **Secção 6:** "second experimental behavioral experiment" está repetido. O "6.0.1 Broader impact statement" não deve ter numeração.
- [ ] **Referências:** na [6] sobra "Available online.."; na [30] falta o nome da revista; confirma os autores da [22].
- [ ] **Uma frase sobre ética:** como trataste e guardaste as respostas nocivas geradas.

> Com os pontos a) a d) da revisão e os pontos 1 a 4 resolvidos, acho que está pronto para submeter. O Rúben deve confirmar o enquadramento final.
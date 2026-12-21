Co-occorrenza nei dati delle transazioni, oggetti che tendono a comparire insieme. Per esempio "chi compra pane e latte compra anche burro". Predizione per le pubblicità. Le regole sono utili perché rivelano pattern nascosti e riassumono un dataset grande in poche regole semplici.

Un esempio di regola e $\text{pane}, \text{latte} \to \text{burro}$. La correlazione non indica causa.

## Formalità

- Una **==transazione==** è un record, l'insieme di oggetti osservati insieme (in un acquisto, in un clic).
- Un **==oggetto==** è un singolo valore di interesse; potenzialmente le chiavi delle colonne binarie.
- Un **itemset** è un insieme di oggetti, un ==$k$-**itemset**== è un itemset che contiene esattamente $k$ oggetti; sono insiemi, quindi non ordinati.

Una **association rule** ha la forma $X \to Y$ dove $X \cap Y = \emptyset$. $X$ è l'==antecedente==, $Y$ è il ==conseguente==. Significa che le transazioni che contengono $X$ tendono a contenere $Y$.

## Tendere

Cosa significa nel pratico? Bisogna essere precisi.

- Sia $N$ il numero totale di transazioni.
- Dato un insieme $X$, sia $count(X)$ il numero di transazioni che contengono interamente $X$.

Allora ci sono tre misure di cui possiamo parlare:
- $support(X)=\dfrac{count(X)}{N}$, con proprietà $support(X \to Y) = support (X \cup Y)$
- $confidence (X \to Y) = \dfrac{support(X \cup Y)}{support(X)} = P(Y | X)$
- $lift(X \to Y)=\dfrac{confidence(X \to Y)}{support(Y)}=\dfrac{support(X \cup Y)}{support(X)support(Y)}$

Il supporto ci dice quanto è comune il pattern, e va da $0$ a $1$, serve per scartare i pattern troppo rari. La confidenza ci dice quanto è affidabile l'implicazione. Il lift confronta l'associazione con tirare a caso (cioè, se i dati fossero casuali, la cooccorrenza sarebbe più di questo?), vicino a $1$ ci dice che è a caso, se ci si allontana ci dice che c'è associazione positiva o negativa.

Cioè, per esempio, se semplicemente $Y$ è molto comune, allora la confidenza di $X \to Y$ sarà alta per qualunque $X$ preso a caso.

## Riassunto di Copilot

### Frequent-Itemset Algorithms
#### Apriori

Uses the **downward-closure principle**:
- If an itemset is frequent, all its subsets are frequent.
- If an itemset is infrequent, all its supersets can be discarded.

Apriori works breadth-first, generating and pruning candidate itemsets. It is simple but may require many database scans and generate many candidates.

#### FP-Growth

Compresses the database into an **FP-tree** and mines frequent patterns recursively without candidate generation. It generally requires fewer scans than Apriori and works well when transactions share common prefixes.

### Interestingness Measures

Support, confidence, and lift capture different properties. Other useful measures include:

- **Leverage**: Difference between observed co-occurrence and independence.
- **Conviction**: How often a rule is violated compared with chance.
- **Odds ratio and Yule's Q**: Measure changes in odds.
- **Phi coefficient**: Correlation between two binary variables.
- **Jaccard, cosine, and Kulczynski**: Measure overlap or co-presence.
- **All-confidence**: Ensures a rule is strong in both directions.

Null-invariant measures are useful for sparse databases because they ignore the large number of transactions containing neither item.

### Practical Issues

- Many rules are redundant or near-duplicates.
- Rare-item patterns may be missed by a high support threshold.
- A high threshold misses useful rare events; a low threshold creates more noise and candidates.
- Thresholds and final results should be interpreted using domain knowledge.
- Association rules do not capture event order; sequential pattern mining is more appropriate for ordered customer journeys or click sequences.

**Key idea**: A good rule set is not large—it should be frequent, reliable, stronger than chance, understandable, and useful.
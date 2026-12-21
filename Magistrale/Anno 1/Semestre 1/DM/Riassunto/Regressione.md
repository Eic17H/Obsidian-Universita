Il target è una quantità continua. A seconda del tipo di target varia anche l'approccio (regola di predizione, metriche di valutazione, la perdita da minimizzare).

La quantità principale a cui si fa attenzione è il ==residuo==. $e_i=y_i - \hat y_i$, la differenza tra il valore osservato e il valore predetto. Se ci sono pochi residui grandi, è una particolarità dei dati, se invece sono costantemente grandi c'è un problema col modello.

Tutti i modelli si confrontano con una baseline:
- Una baseline costante predice la media o la mediana per il target di training per ogni caso;
- Una baseline *di dominio* usa una regola semplice, come l'ultimo valore osservato, ed è spesso la migliore per le serie basate sul tempo.

Un modello complesso che non è meglio della baseline non è utile.

## Regressori lineari

La <span class="dem">[[Regressione lineare|regressione lineare]]</span> predice il target come somma pesata delle feature e seleziona i pesi sulla base dei ==quadrati minimi==, cioè si minimizza la somma dei residui al quadrato. I residui si fanno al quadrato per avere un valore assoluto in automatico e per avere una grande differenza di penalizzazione tra errori piccoli ed errori grandi (c'è più differenza tra $1$ e $9$ che tra $1$ e $3$).$$\hat y = \beta _0 + \beta _1 x _1 + \cdots + \beta _p x_p = \beta _0 +  \beta ^T x\qquad \min \limits _ \beta \sum \limits _ i (y_i - \hat y_i)^2$$
Dato un indice $j$, $\beta _j$ è il cambiamento predetto in $\hat y$ quando $x_j$ aumenta di $1$ e tutte le altre $x$ restano uguali.

Il modello è lineare in $\beta$, non necessariamente in $x$, perché potresti avere un certo $\phi(x)$ non lineare al posto di $x$ e basta. Infatti la regressione polinomiale è un caso specifico in cui $\phi_d(x)=x^d$ (oppure no, non ho capito).

## Regressori non lineari

### Support Vector Regression

Fitta $f(x) = w^T x+b$ con margine di errore $\varepsilon$. Solo i punti con errore maggiore di $\varepsilon$ sono penalizzati, e la penalizzazione usa una formula che corregge per l'influenza del valore di $\varepsilon$: $L_\varepsilon = \max(0, |y-f(x)|-\varepsilon)$. L'obiettivo è di tenere $w$ piccolo (funzione semplice) e di avere poche violazioni ($C$ è il costo di una violazione).

Con un kernel il modello diventa non-lineare, $f(x)=\sum \limits _i c_i K(x_i, x)+b$, dove solo i vettori di supporto hanno $c_i \neq 0$. Non ho capito.

### Trees and tree ensembles

Boh guarda boh.

## Valutare una regressione

### Metriche di errore

Ci sono due tipi di metriche: quelle che mantengono l'unità originale (o un'unità derivata), e quelle relative espresse in percentuale. Vedi <span class="csmn">[[Problema#Condizionamento e propagazione dell'errore|CSMN]]</span>.

Metriche assolute:
- $MAE$: $\frac1n\sum _i |y_i - \hat y _i|$ mean absolute error, errore assoluto medio.
- $MSE$: $\frac1n\sum_i(y_i-\hat y_i)^2$ mean squared error, errore quadrato medio, gli errori grandi si fanno sentire di più, ma l'unità va al quadrato.
- $RMSE$: $\sqrt{MSE}$, quindi riporta l'unità all'originale; è sempre $\geq MAE$.
- $R^2$: $1-\frac{SSE}{SST}$ coefficiente di determinazione, il confronto con la baseline della media.

$R^2$ è ovviamente la più particolare. $SSE=\sum_i(y_i-\hat y_i)^2$, sum of squared errors, $SST=\sum_i(y_i - \bar y)^2$, essenzialmente $SSE$ per il modello che predice sempre la media.Un punteggio di $1$ significa che il nostro modello è perfetto, un punteggio di $0$ significa che è equivalente a predire sempre la media, e un punteggio negativo significa che è peggio di predire sempre la media.

Metriche relative:
- $MAPE$: $\frac{100\%}{n}\sum_i\frac{|y_i - \hat y_i|}{y_i}$ mean absolute percentage error.
- $SMAPE$: $\frac{100\%}{n}\sum_i\frac{|y_i - \hat y_i|}{|y_i|+|\hat y_i|}$ MAPE simmetrico, ci sono diverse versioni, e diversi modi per gestire $0/0$.
- $WAPE$: $100\% \cdot \frac{\sum _i |y_i - \hat y_i|}{\sum _i |y_i|}$ APE pesato, errore totale fratto grandezza totale.
- $RMSLE$: $\sqrt{\frac1n \sum_i (\ln (1+\hat y _i)- \ln (1+y_i))^2}$ root mean squared logarithmic error, errore in scala logaritmica, quindi raddoppiare un valore ti costa uguale che sia da $10$ a $20$ o da $100$ a $200$.

Per le metriche relative, visto che parliamo in percentuale, scriviamo $100\%$ al posto di $1$.

### Confronto delle metriche

- **Sensibilità agli errori grandi**: confrontiamo per esempio MAE ed RMSE, il modello $(0,0,0,8)$ ha punteggi $2$ e $4$, mentre $(3,3,3,3)$ ha $3$ per entrambi, quindi le due metriche mettono questi due modelli in ordini diversi in classifica: MAE preferisce un modello che ha spesso ragione anche se certe volte è molto sbagliato, RMSE preferisce un modello che rimane sempre vicino alla verità. La metrica va scelta prima di applicarla, a seconda di quale qualità ci interessa.
- **Dipendenza dalle unità**: se scaliamo il target e le predizioni, cioè cambiamo unità, per esempio, da metri a centimetri, MAE ed RMSE si moltiplicano per $10$ ed MSE per $100$, ma $R^2$ resta uguale, quindi per confrontare le metriche dobbiamo tenere le stesse unità.
- **Baseline e skill**: facciamo il rapporto del punteggio della baseline col punteggio del modello, quindi se la baseline ha $MAE=4$ e il modello ha $MAE=3$, lo *skill score* è $0.25$. Vogliamo che il punteggio sia positivo.
- **Sottogruppi**: se facciamo la media di tutto, ci perdiamo gruppi in cui il modello ha un errore grandissimo, solo perché nella maggior parte dei gruppi il modello funziona bene.
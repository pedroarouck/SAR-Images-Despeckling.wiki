# A Distribuição (G^0) para Dados com Ruído Speckle

## Origem e referência

Esta página apresenta o embasamento teórico completo da **distribuição (G^0)** aplicada à modelagem estatística de dados com **ruído speckle**, conforme desenvolvido no artigo:

**Nascimento, A. D. C.; Cintra, R. J.; Frery, A. C.**
*Hypothesis Testing in Speckled Data With Stochastic Distances*
IEEE Transactions on Geoscience and Remote Sensing, vol. 48, nº 1, pp. 373–385, 2010.
DOI: 10.1109/TGRS.2009.2025498

**BibTeX:**

```bibtex
@article{Nascimento_2010,
   title={Hypothesis Testing in Speckled Data With Stochastic Distances},
   volume={48},
   ISSN={1558-0644},
   url={http://dx.doi.org/10.1109/TGRS.2009.2025498},
   DOI={10.1109/tgrs.2009.2025498},
   number={1},
   journal={IEEE Transactions on Geoscience and Remote Sensing},
   publisher={Institute of Electrical and Electronics Engineers (IEEE)},
   author={Nascimento, A.D.C. and Cintra, R.J. and Frery, A.C.},
   year={2010},
   month=jan,
   pages={373--385}
}
```

Todo o conteúdo apresentado corresponde **exclusivamente à Seção II** do artigo (*The (G^0) Distribution for Speckled Data*), sem antecipar resultados, testes estatísticos ou distâncias estocásticas.

---

## 1. Ruído speckle em sistemas de imagem coerente

O **ruído speckle** é característico de sistemas de imagem que utilizam **iluminação coerente**, como o Radar de Abertura Sintética (SAR). Nesse tipo de sistema, o sinal registrado em cada pixel resulta da interferência construtiva e destrutiva de múltiplas ondas retroespalhadas por pequenos dispersores presentes dentro de uma mesma célula de resolução.

Como consequência, mesmo regiões fisicamente homogêneas apresentam variações aleatórias de intensidade. Diferentemente do ruído presente em imagens ópticas, o speckle **não é aditivo**, mas **multiplicativo**, e depende diretamente das propriedades físicas do alvo observado.

---

## 2. Modelo multiplicativo para dados speckle

A modelagem estatística de imagens SAR baseia-se no **modelo multiplicativo**, que decorre diretamente da física do processo de formação da imagem. A intensidade observada em cada pixel é modelada como uma variável aleatória (Z), definida por:

[
Z = X \cdot Y
]

onde:

* (X) representa o **retroespalhamento do terreno**, associado à textura e às propriedades físicas da superfície;
* (Y) representa o **ruído speckle**;
* (X) e (Y) são variáveis aleatórias **estatisticamente independentes**.

Neste contexto, considera-se exclusivamente a **imagem em intensidade**, amplamente utilizada em aplicações práticas de SAR.

---

## 3. Modelagem estatística do retroespalhamento (X)

O retroespalhamento do terreno concentra a informação relacionada às características físicas da superfície, como rugosidade, estrutura geométrica, relevo e umidade. Para modelar estatisticamente essa componente, assume-se que a variável aleatória (X) segue uma **distribuição Gamma inversa**, denotada por:

[
X \sim \Gamma^{-1}(\alpha, \gamma)
]

cuja densidade de probabilidade é dada por:

[
f_X(x;\alpha,\gamma) =
\frac{\gamma^{-\alpha}}{\Gamma(-\alpha)}
x^{\alpha-1}
\exp\left(-\frac{\gamma}{x}\right),
\quad x > 0,; -\alpha > 0,; \gamma > 0
]

O parâmetro ( \alpha ) está associado ao **grau de rugosidade ou textura** do terreno, enquanto ( \gamma ) é um parâmetro de **escala**. Essa distribuição é um caso particular da família da **Gaussiana Inversa Generalizada**.

---

## 4. Modelagem estatística do speckle (Y)

Para imagens SAR em intensidade com **um único look**, o speckle segue uma distribuição exponencial de média unitária. Quando é aplicado um processo de **multi-look**, combinando (L) observações independentes, o speckle passa a ser modelado por uma **distribuição Gamma**, dada por:

[
Y \sim \Gamma(L, L)
]

com densidade de probabilidade:

[
f_Y(y;L) =
\frac{L^L}{\Gamma(L)}
y^{L-1}
\exp(-Ly),
\quad y > 0,; L \ge 1
]

O parâmetro (L), denominado **número de looks**, controla a variância do speckle e está diretamente relacionado à razão sinal–ruído da imagem. Neste modelo, assume-se que (L) é conhecido e constante.

---

## 5. Derivação da distribuição (G^0)

Considerando o modelo multiplicativo (Z = X \cdot Y), com:

* (X \sim \Gamma^{-1}(\alpha, \gamma)),
* (Y \sim \Gamma(L, L)),
* independência estatística entre (X) e (Y),

a variável observada (Z) segue a **distribuição (G^0)**, cuja densidade de probabilidade é dada por:

[
f_Z(z;\alpha,\gamma,L) =
\frac{L^L \Gamma(L-\alpha)}
{\gamma^{\alpha} \Gamma(-\alpha)\Gamma(L)}
;
\frac{z^{L-1}}
{(\gamma + Lz)^{L-\alpha}},
\quad z > 0,; -\alpha > 0,; \gamma > 0,; L \ge 1
]

Denota-se, então:

[
Z \sim G^0(\alpha, \gamma, L)
]

---

## 6. Interpretação dos parâmetros da distribuição (G^0)

A distribuição (G^0) é caracterizada por três parâmetros:

* **( \alpha < 0 )** — parâmetro de **rugosidade**:

  * valores próximos de zero (negativos) indicam regiões altamente heterogêneas;
  * valores muito negativos indicam regiões homogêneas.

* **( \gamma > 0 )** — parâmetro de **escala**, relacionado ao nível médio de intensidade do retorno.

* **( L \ge 1 )** — número de **looks**, associado ao processo de aquisição e à redução do ruído speckle.

Esse modelo é suficientemente flexível para representar desde áreas homogêneas até regiões extremamente heterogêneas.

---

## 7. Momentos da distribuição (G^0)

O momento de ordem (r) da variável aleatória (Z) é dado por:

[
\mathbb{E}[Z^r] =
\left(\frac{\gamma}{L}\right)^r
\frac{\Gamma(-\alpha - r)}{\Gamma(-\alpha)}
\frac{\Gamma(L + r)}{\Gamma(L)},
\quad \text{se } -r > \alpha
]

Caso a condição ( -r > \alpha ) não seja satisfeita, o momento correspondente é infinito. Essa propriedade evidencia a influência direta do parâmetro de rugosidade na existência dos momentos estatísticos da distribuição.

---

## 8. Considerações finais da Seção 2

A distribuição (G^0) constitui um modelo estatístico robusto e versátil para dados SAR com ruído speckle, pois respeita a natureza multiplicativa do fenômeno, incorpora propriedades físicas do terreno e fornece uma base sólida para inferência estatística em imagens de radar.

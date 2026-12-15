# Previsão de demanda: quanto custa não deixar faltar

Com 85 semanas de vendas reais de um marketplace, seis métodos empatam em cerca de 21% de erro. O que muda o resultado é a folga: **27% a mais no estoque leva a demanda atendida de 87% para 97%**, e a sobra de 12% para 28%.

![Resultado](images/hero.png)

## Problema
**Quanto preparar de cada categoria para a semana que vem, sem faltar e sem encalhar?**

## Dados
- **Fonte:** [olist/work-at-olist-data](https://github.com/olist/work-at-olist-data). **Dados reais** e anonimizados de um marketplace brasileiro.
- Janeiro de 2017 a agosto de 2018: 85 semanas e 15 categorias, que somam 80% dos 108.847 itens vendidos.
- Cortei o fim de agosto de 2018: os pedidos somem aos poucos porque a extração acabou, não porque a venda caiu.

| Coluna | Significado |
|---|---|
| semana | Segunda-feira de cada semana |
| cat | Categoria do produto |
| y | Itens vendidos na semana |

**Termos:** *WAPE* é o erro total dividido pela venda total. *Viés* diz se o método erra sempre para o mesmo lado.

## Abordagem
1. **Prova semana a semana:** nas últimas 26, prever a seguinte só com o passado.
2. **Seis métodos**, da última semana repetida ao gradient boosting.
3. **Folga de estoque** calculada nos erros das 10 primeiras semanas e conferida nas 16 seguintes.

## Resultados
| Método | Erro (WAPE) | Viés |
|---|---|---|
| Regressão (Ridge) | 20,8% | +5,0% |
| **Suavização exponencial** | **21,1%** | **−0,8%** |
| Última semana | 21,4% | −0,1% |
| Gradient Boosting | 21,7% | +2,3% |
| Média de 4 semanas | 22,8% | −1,1% |

| Estratégia | Demanda atendida | Sobra |
|---|---|---|
| Só a previsão | 87% | 12% |
| Folga de 20% | 95% | 23% |
| Folga de 27% | 97% | 28% |
| Folga de 35% | 98% | 35% |

## Conclusão
O modelo complexo não se pagou: fico com o que cabe numa planilha e tem pouco viés. A decisão que vale dinheiro é a folga, e ela depende de quanto custa faltar e quanto custa sobrar em cada categoria.

## Limitações
- Menos de dois anos de história: não dá para aprender o padrão do ano, nem prever a próxima Black Friday.
- A folga de 90% cobriu 78% das semanas, porque a calibração pegou um período mais calmo.
- A base mostra o que vendeu, não o que o cliente procurou e não achou.

## Próximos passos
- Folga diferente por categoria, conforme o custo de faltar
- Incluir promoções e datas especiais

## Tecnologias
Python (pandas, scikit-learn, matplotlib) · séries temporais · IA

## Como rodar
Abra `demand_forecast.ipynb` no Google Colab e clique em "Executar tudo". Os dados são baixados na primeira execução.

---
*Construído com apoio de IA; a pergunta de negócio, as decisões e as conclusões são minhas.*

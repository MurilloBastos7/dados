# Análise de Pedidos – Novamart

## Do que se trata

A Novamart é uma loja virtual (fictícia) que vende de tudo um pouco: eletrônicos, roupas, livros, cosméticos, artigos esportivos e coisas pra casa.

O Ricardo, que é o gestor da loja, pegou uma planilha com 20 mil pedidos e pediu pra gente entender o que está rolando: quanto o pessoal gasta, quanto demora a entrega, o frete e se os clientes gostaram das compras. Só que ele não manja de estatística, então a ideia foi fazer tudo de um jeito que dê pra entender sem precisar de diploma.

## O que eu fiz

Basicamente, peguei a planilha e fui fazendo perguntas pra ela, uma por uma. Pra cada pergunta eu:

1. escrevi um código curto pra olhar os dados;
2. rodei o código e vi o resultado;
3. desenhei um gráfico, quando ajudava a entender;
4. escrevi, com as minhas palavras, o que aquilo significa.

Os resultados mais legais que apareceram:

- **O pedido típico custa uns R$ 159.** A média fica em R$ 266, mas isso acontece porque uns poucos pedidos caríssimos puxam o número pra cima. Por isso, pra falar de "compra normal", a mediana faz mais sentido.
- **A maioria das entregas chega em 4 a 7 dias.** Mas tem um grupo de pedidos que demora bem mais, até 40 dias. Isso pode ser atraso de verdade ou erro na hora de registrar, e vale investigar.
- **Quase 17% dos pedidos têm frete grátis.**
- **A nota média de satisfação é 4,05.** Só que 3.200 pedidos não têm nota, então não dá pra dizer que todo mundo gostou.
- **A maior parte dos compradores tem entre 25 e 50 anos.**
- **A maioria dos pedidos tem só 1 ou 2 itens.** Tem um grupinho com 12, 16 ou 20 itens que chama atenção e pode ser compra de empresa ou erro.

## O que tem no repositório

- `analise_novamart.ipynb`: o notebook principal, já rodado, com códigos, resultados, gráficos e explicações.
- `pedidos_novamart.csv`: a planilha usada na análise.
- `README.md`: este arquivo.
- Os arquivos `.png`: os gráficos salvos separadamente.
- `analise_novamart.py`: a versão só com código, sem as explicações.

## Bibliotecas usadas

- **pandas**: pra ler e organizar a tabela.
- **matplotlib**: pra desenhar os gráficos.
- **seaborn**: pra deixar os gráficos mais fáceis de fazer e de ler.

## Como rodar

1. Coloque o `analise_novamart.ipynb` e o `pedidos_novamart.csv` na **mesma pasta**.
2. Instale as bibliotecas, se ainda não tiver:

   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. Abra o notebook com `jupyter notebook analise_novamart.ipynb` (ou pelo VS Code).
4. Rode tudo de cima pra baixo (no Jupyter: *Kernel → Restart & Run All*).

O CSV é carregado com um caminho relativo (`pd.read_csv("pedidos_novamart.csv")`), então não precisa mexer em nada se os dois arquivos estiverem juntos.

## Dica final

Os números e gráficos mostram **o que aconteceu**. Os motivos (tipo "a transportadora tá demorando") e as soluções são **hipóteses**, e precisariam ser testadas de verdade antes de a loja mudar qualquer coisa.

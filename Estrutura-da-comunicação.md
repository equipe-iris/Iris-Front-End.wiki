Este documento tem como objetivo definir a tipagem da comunicação entre o front-end e o back-end para a montagem das interfaces do Íris.

**Importante**: necessário definir como vamos trabalhar com as filtragens de tempo, quais serão os períodos e como os endpoints vão lidar com filtros específicos para cada gráfico ou componente dos dashboards.

***última atualização: 27/03/2025***

## Dashboards
### Cards de quantidades de chamados
São separados em 2, mas acredito que possam ser enviados juntos.
```ts
interface CardsChamados {
	total_chamados: number
	chamados_dia: number
}

//exemplo
let quantidade_chamados: CardsChamados = {
	total_chamados: 50,
	chamados_dia: 8
}

```

---
### Categorização dos chamados
Categorias: Dúvida, Reclamação, Suporte <br>
![Pasted image 20250325202034](https://github.com/user-attachments/assets/07514175-4f61-490f-b64b-d93de9227de5)
```ts
interface CategoriaChamados {
	categoria: string
	quantidade: number //contagem de ocorrências
}

//exemplo
let categorias_chamados: CategoriaChamados[] = [
	{
		categoria: "duvida", //lowercase e sem caracteres especiais
		quantidade: 15
	},
	{
		categoria: "suporte",
		quantidade: 40
	}, ...
]
```

---
### Score de satisfação dos clientes

A ideia, pelo menos inicial, é de fazer um algoritmo simples capaz de tirar uma porcentagem de satisfação a partir das classificações de emoção dos chamados. Isso dá pra ser feito a partir de uma média ponderada. Exemplo:

**Definir pesos para cada classe:**
- Positivo: 50
- Neutro: 30
- Negativo: 20

**Separar os chamados do período específico (*não definido ainda*)**
Supor 20 chamados, onde:
- 12 são Positivos
- 5 são Neutros
- 3 são Negativos

**Realizar o cálculo da média ponderada** <br>
MP = (12x50) + (5x30) + (3x20)/100 <br>
MP = 810/100 <br>
MP = 81% <br>

é simples, mas pode ser que atenda às necessidades <br>

![Pasted image 20250326031611](https://github.com/user-attachments/assets/37b68c69-d700-41e3-85c8-0d24dbffcb38)
```ts
interface ScoreSatisfacao {
	score: number //cálculo informado acima
	quantidade_chamados: number //número de chamados que compõem o score
}

//exemplo
let score_satisfacao: ScoreSatisfacao = {
	score: 81,
	quantidade_chamados: 20
}
```

---
### Evolução da satisfação
A mesma ideia de satisfação, porém com médias diárias ao longo de períodos que a gente definir. Ex: última semana, último mês <br>

![Pasted image 20250325210715](https://github.com/user-attachments/assets/3a0eaf1c-6dd2-441a-95ad-0fdf49cbe017)
```ts
interface ScoreSatisfacaoDiario {
	data: date
	score: number
	quantidade_chamados: number
}

//exemplo:
let score_satisfacao_periodo: ScoreSatisfacaoDiario[] = [
	{
		data: "2024-04-01",
		score: 60,
		quantidade_chamados: 15
	},
	{
		data: "2024-04-02",
		score: 90,
		quantidade_chamados: 5
	}, ...
]
```

---
### Tempo médio de atendimento
Fica pendente pra gente bolar uma forma de calcular esse tempo médio <br>

![Pasted image 20250326025900](https://github.com/user-attachments/assets/4ea666f0-0178-4056-90c0-23938188296f)
```ts
interface TempoMedioAtendimento {
	date: date
	tempo_medio: number //horas? Minutos?
}

//exemplo
let tempo_medio_atendimento_periodo: TempoMedioAtendimento[] = [
	{
		data: "2024-04-01",
		tempo_medio: 2
	},
	{
		data: "2024-04-01",
		tempo_medio: 2
	}, ...
]
```

---
### Pontos recorrentes
Contagem de palavras-chave que mais se repetem, com um certo tratamento pode representar as maiores dúvidas, fontes de reclamação ou afins. Não se sabe ao certo ainda sobre a necessidade de ter isso ou não, foi apenas uma das ideias que surgiu.
```ts
interface PontosRecorrentes {
	palavra_chave: string,
	quantidade: number
}

//exemplo
let pontos_recorrentes_periodo: PontosRecorrentes[] == [
	{
		palavra_chave: "lentidão",
		quantidade: 3
	},
	{
		palavra_chave: "sistema",
		quantidade: 5
	}, ...
]
```

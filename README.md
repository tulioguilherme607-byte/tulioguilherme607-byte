![Tulio Guilherme — Back-end, Python e SQL · Goiânia, Brasil](./assets/tulio.svg)

[**LinkedIn**](https://www.linkedin.com/in/tulio-guilherme-6a26813b0/) · [E-mail](mailto:tulioguilherme607@gmail.com) · [Portfólio](https://github.com/tulioguilherme607-byte/portfolio) · [Instagram](https://www.instagram.com/tulioo.guilherme/)

Estudo **Engenharia de Software na UNIALFA** e trabalho com suporte a sistemas ERP. Quando uma comissão sai diferente do esperado, uso **Oracle SQL** para rastrear a venda, conferir as devoluções e identificar qual regra definiu o valor.

Meu próximo passo é o **back-end com Python e PostgreSQL**. Quero usar essa base para trabalhar com engenharia de IA.

### SQL na prática

**Como uma venda de R&#36;&nbsp;1.000 vira R&#36;&nbsp;1.850 em um relatório?**

Imagine duas devoluções, uma de R&#36;&nbsp;100 e outra de R&#36;&nbsp;50. O valor líquido deveria ser **R&#36;&nbsp;850**. O erro está na forma como a consulta junta as tabelas.

<details>
<summary><b>Ver a consulta corrigida</b></summary>

Um `JOIN` direto repete o valor da venda em cada linha de devolução. Se o relatório somar essas linhas, ele vai calcular `(1000 − 100) + (1000 − 50)`.

A solução é somar as devoluções **por venda** antes do `JOIN`. O exemplo abaixo usa dados fictícios e pode ser executado no PostgreSQL ou no SQLite.

```sql
WITH vendas (id, valor) AS (
    VALUES (1, 1000), (2, 400)
),
devolucoes (venda_id, valor) AS (
    VALUES (1, 100), (1, 50)
),
por_venda AS (
    SELECT venda_id, SUM(valor) AS total
    FROM devolucoes
    GROUP BY venda_id
)
SELECT v.id, v.valor - COALESCE(d.total, 0) AS liquido
FROM vendas v
LEFT JOIN por_venda d ON d.venda_id = v.id
ORDER BY v.id;
```

A primeira venda retorna **R&#36;&nbsp;850**. A segunda, sem devoluções, mantém os **R&#36;&nbsp;400** graças ao `LEFT JOIN` e ao `COALESCE`.

</details>

<details>
<summary>About me in English</summary>

I'm a Software Engineering student at UNIALFA in Goiânia, Brazil. I work in ERP support, where I use Oracle SQL to investigate commission discrepancies and trace how returns affect payouts.

I'm studying Python and PostgreSQL to move into back-end development. My long-term goal is to work in AI engineering.

</details>

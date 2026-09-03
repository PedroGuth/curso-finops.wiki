# FinOps na AWS

Bem-vindo ao material de apoio do curso **[FinOps na AWS](https://turing.education/finops)**.

Este repositório é **aberto e gratuito**, licença MIT. Não precisa se matricular em nada
para clonar, rodar e usar tudo o que está aqui.

## Comece em três comandos

```bash
git clone https://github.com/PedroGuth/curso-finops.git
cd curso-finops
make audit          # auditoria completa da conta
```

`make audit` roda [`scripts/finops-audit.sh`](https://github.com/PedroGuth/curso-finops/blob/main/scripts/finops-audit.sh)
e aponta onde há desperdício. Precisa de credenciais AWS configuradas com permissão de
leitura — veja o [GETTING-STARTED](https://github.com/PedroGuth/curso-finops/blob/main/GETTING-STARTED.md).

## O que tem aqui

Os arquivos do repositório são a fonte da verdade. Esta wiki é o índice — quando divergirem,
o repositório está certo.

| Pasta | Quantidade | Para que serve |
|---|---|---|
| [`labs/`](https://github.com/PedroGuth/curso-finops/tree/main/labs) | 6 laboratórios | Prática guiada, de tags a instance scheduler |
| [`scripts/`](https://github.com/PedroGuth/curso-finops/tree/main/scripts) | 6 scripts | Auditoria e limpeza: snapshots órfãos, EIPs sem uso, RDS parado, gp2→gp3 |
| [`tools/`](https://github.com/PedroGuth/curso-finops/tree/main/tools) | 5 ferramentas | Otimizador de custos, calculadora de RI, dashboard, alertas de anomalia |
| [`terraform/`](https://github.com/PedroGuth/curso-finops/tree/main/terraform) | 5 módulos | `budget-alerts`, `instance-scheduler`, `landing-zone-finops`, `s3-lifecycle`, `vpc-endpoints` |
| [`queries/`](https://github.com/PedroGuth/curso-finops/tree/main/queries) | 9 queries SQL | Cost and Usage Report: custo por serviço, tag, região, transferência de dados |
| [`runbooks/`](https://github.com/PedroGuth/curso-finops/tree/main/runbooks) | 4 runbooks | Custo inesperado, recurso esquecido, nova conta AWS, Savings Plan expirando |
| [`policies/`](https://github.com/PedroGuth/curso-finops/tree/main/policies) | 5 policies | SCPs e IAM que barram gasto antes de acontecer |
| [`templates/`](https://github.com/PedroGuth/curso-finops/tree/main/templates) | 3 templates | Relatório mensal, relatório executivo, plano de otimização |
| [`checklists/`](https://github.com/PedroGuth/curso-finops/tree/main/checklists) | 1 checklist | Pilar de otimização de custos do Well-Architected |

## Documentos de referência

- **[CHEATSHEET](https://github.com/PedroGuth/curso-finops/blob/main/CHEATSHEET.md)** — comandos e limites que você vai consultar toda semana
- **[GLOSSARIO](https://github.com/PedroGuth/curso-finops/blob/main/GLOSSARIO.md)** — o vocabulário de FinOps sem enrolação
- **[CERTIFICACOES](https://github.com/PedroGuth/curso-finops/blob/main/CERTIFICACOES.md)** — guia de estudo para as certificações AWS
- **[DECISOES](https://github.com/PedroGuth/curso-finops/blob/main/DECISOES.md)** — por que este repositório é do jeito que é
- **[FAQ](https://github.com/PedroGuth/curso-finops/blob/main/FAQ.md)** — dúvidas frequentes

## Onde perguntar

Abra uma **[dúvida sobre o curso](https://github.com/PedroGuth/curso-finops/issues/new?template=duvida.yml)**
aqui no repositório. Não precisa estar matriculado.

Achou um bug num script? Use o
**[template de bug](https://github.com/PedroGuth/curso-finops/issues/new?template=bug.yml)**.

## O curso

As 54 aulas em 10 módulos, com certificado de conclusão, estão em
**[turing.education/finops](https://turing.education/finops)**. O repositório cobre a
prática; o curso cobre o raciocínio por trás de cada decisão de custo.

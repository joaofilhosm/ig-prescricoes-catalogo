# Catalogo de prescricoes (ig-prescricoes)

Dados publicados pelo agente [`ig-prescricoes`](https://github.com/joaofilhosm/ig-prescricoes),
no schema do PlantaoN.

| Arquivo | Conteudo |
| --- | --- |
| `dados/quadros.json` | prescricoes completas (antecedente, caso clinico, itens com posologia, atencao, referencia) |
| `dados/indice.json` | indice leve, para listas e busca |
| `dados/estado.json` | estado do agente: posts vistos, ignorados e erros |
| `dados/fila.json` | fila manual de posts |

O agente so publica depois de passar sem nenhum achado no controle de qualidade
(porta do `scripts/qa_dados.py` do PlantaoN). Cada item guarda a proveniencia:
autor do post, link do carrossel e a referencia citada no slide.

Consumo:
```bash
curl https://ig-prescricoes.vercel.app/api/catalog
curl https://ig-prescricoes.vercel.app/api/catalog?formato=indice
```

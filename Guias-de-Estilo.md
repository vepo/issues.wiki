# Referências
* [Mastering CRUD Operations: a Framework for Seamless Product Design](https://medium.com/design-bootcamp/mastering-crud-operations-a-framework-for-seamless-product-design-2630affbc1e5)
* [10 heurísticas de Nielsen para o design de interface](https://brasil.uxdesign.cc/10-heur%C3%ADsticas-de-nielsen-para-o-design-de-interface-58d782821840)

# Terminologia
| **Termo**  | **Tradução** (_en_) |
| ---------- | ------------------- |
| Ticket     | Ticket              |
| Processo   | Workflow            |
| Projeto    | Project             |
| Comentário | Comment             |
| Categoria  | Category            |
| Historico  | History             |
| Usuário    | User                |
| Role       | Papel               |
| Status     | Status              |
| Transição  | Transition          |

# Identidade Visual

## Cores

| Elemento  | Fundo   | Cor     |
|-----------|--==-----|---------|
| Cabeçalho | #01172F | #FFFFFF |


# Páginas

## CRUD

### Criação

```
+------------------------------------------------------------------------------+
| [LOGO]  VISUALIZAÇÃO DE ENTIDADES                               [Usuário] ▼  |
+---------------------+---------------------------------------+----------------+
| Home > Entidades > Listagem                                 | + Nova Entidade|
+-------------------------------------------------------------+----------------+
| 🔍 Buscar: [                         ] [Filtrar ▼]          Ordenar por: ▼   |
+------------------------------------------------------------------------------+
| #  | NOME           | TIPO       | STATUS    | CRIAÇÃO    | AÇÕES            |
+----+----------------+------------+-----------+------------+------------------+
| 1  | Entidade A     | Tipo X     | Ativo     | 2023-01-15 | [Editar] [🗑️]    |
| 2  | Entidade B     | Tipo Y     | Inativo   | 2023-02-20 | [Editar] [🗑️]    |
| 3  | Entidade C     | Tipo Z     | Ativo     | 2023-03-10 | [Editar] [🗑️]    |
| 4  | Entidade D     | Tipo X     | Pendente  | 2023-04-05 | [Editar] [🗑️]    |
| 5  | Entidade E     | Tipo Y     | Ativo     | 2023-05-12 | [Editar] [🗑️]    |
+----+----------------+------------+-----------+------------+------------------+
| Exibindo 5 de 128 entradas                                                   |
+-------+----------------------------------------------------------------------+
| ◄ Anterior | 1 | 2 | 3 | ... | 10 | Próximo ►       Mostrar: [10] ▼ itens    |
+------------------------------------------------------------------------------+
| Ações em lote: [Selecionar todas] [Exportar] [Ativar] [Desativar] [Excluir]  |
+------------------------------------------------------------------------------+
```
### Edição

```
+-----------------------------------------------------------------------------+
| [LOGO]  EDITAR ENTIDADE                                      [Usuário] ▼    |
+---------------------+---------------------------------------+---------------+
| Home > Entidades > Editar                                    | [Voltar]     |
+-------------------------------------------------------------+---------------+
|                                                                             |
|  Nome da Entidade: [Entidade A                                  ]           |
|                                                                             |
|  Tipo:          [Tipo X      ▼]                                             |
|  Status:        [Ativo       ▼]                                             |
|  Data Início:   [2023-01-15 📅]                                             |
|                                                                             |
|  Descrição:                                                                 |
|  [Lorem ipsum dolor sit amet, consectetur adipiscing elit...    ]           |
|  [                                                              ]           |
|                                                                             |
|  Configurações Avançadas:                                                   |
|  [✓] Opção 1      [✓] Opção 2      [ ] Opção 3                              |
|                                                                             |
+-----------------------------------------------------------------------------+
|                                                                             |
|  [Cancelar]                          [Salvar Alterações]                    |
|                                                                             |
+-----------------------------------------------------------------------------+
```
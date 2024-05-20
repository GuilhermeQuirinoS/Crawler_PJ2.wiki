| UC01  | - Buscar
|-------------------------|--------------------------------------------|
| Atores                  | Usuário |
| Sumário                 | Permite a busca por conteúdo no Crawler.            |
| Pré-Condições           | NULL|
| Pós-Condições           | NULL |

## Fluxo Principal

### 1. Usuário solicita conteúdo (F001)
- O usuário acessa o sistema e faz uma solicitação de conteúdo.

### 2. Usuário recebe resposta (F002)
- O usuário recebe a resposta da solicitação.

## Fluxos Alternativos

### (F001) Fluxo Alternativo - Aplicar Filtros

#### 1. Usuário fornece opções de filtro
- O usuário seleciona e aplica opções de filtro para a solicitação de conteúdo.

#### 2. Retorna ao passo 2 do fluxo principal
- O sistema processa os filtros aplicados e o fluxo retorna ao passo 2 do fluxo principal, onde o usuário recebe a resposta.

### (F002) Fluxo Alternativo - Sem Resposta

#### 1. Conteúdo não encontrado
- O sistema não encontra o conteúdo solicitado.

#### 2. Usuário é notificado
- O usuário recebe uma notificação informando que o conteúdo buscado não foi encontrado.
Claro, aqui está o texto formatado para a Wiki do GitHub:

---

# Projeto 02 | CC6522 | MODELAGEM DE SOFTWARE ORIENTADO A OBJETOS | 
## WEB CRAWLER

### Contexto:

Um web crawler, também conhecido como "bot" ou "spider", é um programa automatizado que navega pela internet de forma sistemática e metódica. A principal função de um web crawler é visitar e coletar dados de páginas da web para indexação, armazenamento e posterior processamento. Aqui estão alguns pontos-chave sobre como funciona um web crawler e suas funcionalidades:

### Como Funciona um Web Crawler

1. **URLs Iniciais (Seed URLs)**
   - O processo de rastreamento começa com uma lista de URLs iniciais. Estes são os pontos de partida que o crawler usa para começar a explorar a web.

2. **Navegação e Extração de Links**
   - O crawler acessa cada URL na lista inicial, baixa o conteúdo da página e extrai todos os links presentes na página. Esses links são adicionados a uma lista de URLs a serem visitados.

3. **Recursão**
   - O crawler repete o processo para cada novo URL encontrado, acessando o conteúdo das páginas e extraindo mais links, ampliando assim a rede de páginas visitadas.

4. **Resolução de DNS**
   - Para acessar uma página web, o crawler converte o nome do domínio em um endereço IP através de um servidor DNS.

5. **Armazenamento de Dados**
   - O conteúdo das páginas visitadas é armazenado em cache ou em um banco de dados para posterior processamento, análise e indexação.

6. **Deduplicação**
   - Para evitar a coleta de conteúdo duplicado, o crawler verifica se a página já foi visitada antes de armazenar os dados novamente. Técnicas como checksums ou filtros Bloom podem ser usadas para detectar duplicatas.

7. **Filtragem de URLs**
   - O crawler pode aplicar filtros para rastrear apenas certos tipos de arquivos ou domínios, dependendo dos requisitos do sistema ou das políticas do site.

### Funções e Aplicações de um Web Crawler

1. **Indexação para Motores de Busca**
   - Os motores de busca, como Google e Bing, usam crawlers para coletar informações de páginas web e indexá-las, permitindo que os usuários encontrem conteúdo relevante através de consultas de pesquisa.

2. **Monitoramento de Preços**
   - Sites de comparação de preços utilizam crawlers para coletar dados sobre produtos e preços de diferentes e-commerces.

3. **Análise de Conteúdo**
   - Empresas e pesquisadores utilizam crawlers para coletar dados para análises de mercado, tendências e comportamento do usuário.

4. **Verificação de Links**
   - Ferramentas de verificação de links utilizam crawlers para identificar links quebrados ou desatualizados em um site.

5. **Coleta de Dados para Aplicativos Web**
   - Muitos aplicativos web dependem de crawlers para coletar e agregar informações de várias fontes.

### Desafios e Considerações

- **Respeito ao Robots.txt**
  - Crawlers devem respeitar as diretrizes especificadas no arquivo `robots.txt` de um site, que indica quais partes do site podem ou não ser rastreadas.

- **Carga no Servidor**
  - Um crawler deve ser projetado para não sobrecarregar os servidores dos sites que visita, controlando a taxa de requisições.

- **Gerenciamento de Dados**
  - Armazenar e processar grandes volumes de dados coletados por crawlers requer sistemas robustos de armazenamento e gerenciamento de dados.

### Conclusão

Os web crawlers são ferramentas essenciais para a coleta e indexação de dados na web. Eles permitem que sistemas automatizados naveguem e coletem informações de forma eficiente e sistemática, servindo de base para motores de busca, aplicativos de análise de dados e muitas outras aplicações.

--- 

Este formato facilita a leitura e compreensão do texto na Wiki do GitHub.
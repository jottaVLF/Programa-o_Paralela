# Resumo
Refatoração em Python aplicando o Princípio da Inversão de Dependência (DIP). O ContentAggregator passa a depender da abstração DataFetcher, permitindo trocar facilmente a fonte de dados (arquivos locais ou web) via injeção de dependência, tornando o sistema flexível, desacoplado e extensível.

📌 Laboratório DIP em Python

Aplicação prática do Princípio da Inversão de Dependência (DIP) utilizando Python, demonstrando como desacoplar módulos e tornar o sistema mais flexível e extensível.

🚀 Objetivo

Refatorar um sistema de agregação de conteúdo para que o módulo principal não dependa de implementações concretas, mas sim de uma abstração.

🧠 Conceitos Aplicados
SOLID (DIP)
Abstração com ABC
Injeção de Dependência
Baixo acoplamento
Extensibilidade de software
🏗️ Estrutura
DataFetcher → Interface (contrato)
LocalFileFetcher → Leitura de arquivos locais
WebDataFetcher → Busca de conteúdo via URL
ContentAggregator → Processamento desacoplado
⚙️ Como funciona

O ContentAggregator recebe qualquer implementação de DataFetcher, permitindo trocar a origem dos dados sem alterar a lógica principal.

🧪 Exemplos
📄 Arquivos locais
aggregator = ContentAggregator(LocalFileFetcher())
aggregator.fetch_and_process_all(["arquivo1.txt"])
🌐 Web
aggregator = ContentAggregator(WebDataFetcher())
aggregator.fetch_and_process_all(["https://example.com"])
📈 Benefícios
Código desacoplado
Fácil manutenção
Alta flexibilidade
Pronto para expansão
🏁 Conclusão

O projeto demonstra como aplicar o DIP na prática, permitindo evoluir o sistema sem modificar o código principal.

Se quiser, posso deixar ele ainda mais “bonito” com badges ou padrão de README profissional 👍****
